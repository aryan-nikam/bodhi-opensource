# Bodhi issue #6222 · Investigation and fix

[GitHub issue #6222](https://github.com/fedora-infra/bodhi/issues/6222) reports that an update watcher saw the initial Bodhi comment on a linked Bugzilla ticket and received no follow-up when someone unpushed the update. The investigation used the browser-based GitHub Codespace at `0c55b95f` on `develop`. The linked Bugzilla ticket could not be opened during the investigation. The regression was reproduced through Bodhi's API with the Bugzilla client mocked.

## How I found the gap

1. The initial Git checks identified the baseline commit. The shell lacked `rg`, so I used `git grep` to search tracked files. Searching the server for `unpush` led to the update model. Searching for callers of `Update.set_request()` then located the API entry point in `services/updates.py`.
2. `POST /updates/{id}/request` checks edit permission and delegates to `Update.set_request()`. `Update.unpush()` changes Koji tags, sets the Bodhi update to `unpushed`, and clears the pending request. The caller adds a comment on the Bodhi update page and queues `bodhi.update.request.unpush` for Fedora Messaging. The database commit triggers publication in `notifications.py`.
3. I followed the Bugzilla calls separately. The `work_on_bugs` Celery task posts the initial comment and updates the bug's status when bugs are linked. The composer calls `Update.modify_bugs()` for testing and stable updates. The unpush branch calls neither path, and the registered Fedora Messaging handlers have no unpush handler. The missing link is a call to the Bugzilla integration after an explicit withdrawal.
4. The existing `test_request_after_unpush` verified the HTTP response and published message. I added `test_unpush_comments_on_linked_bugs` before changing the application. The update reached `unpushed`, and the mocked Bugzilla client recorded zero calls. This reproduced the missing notification with the application running locally.

## What changed and why

| File | Change |
| --- | --- |
| `bodhi-server/bodhi/server/services/updates.py` | For the explicit unpush action, refresh the update's state and lock fields under a database row lock. When the status moves from `testing` to `unpushed`, capture the eligible bug IDs and comment text on the request before commit. |
| `bodhi-server/bodhi/server/webapp.py` | Commit the request's database work, then pass the captured IDs and text to the Bugzilla client. A failed commit or request rollback skips delivery. A `finally` block closes and removes the scoped session even if finalization raises. |
| `bodhi-server/bodhi/server/models.py` | Generate a short withdrawal comment containing the update ID and link. Both withdrawal comments and `Bug.add_comment()` use the same eligibility check for parent security bugs. |
| `bodhi-server/tests/services/test_updates.py` | Verify one comment per linked bug, stable recipients across commit, expected text, and coverage of repeated, rejected, and revoked requests, empty bug lists, and parent security bugs. |
| `bodhi-server/tests/test_webapp.py` | Verify commit-before-notify ordering, skipping delivery on rollback or failed commit, session cleanup, and continuing to the next bug when a Bugzilla call fails. |
| `news/6222.bug` | Add the user-facing release note. |

```mermaid
flowchart TD
    API[Explicit unpush request] --> Lock[Lock update row and read its current status]
    Lock --> Update[Retag Koji builds and set Bodhi status to unpushed]
    Update --> Prepare[Capture eligible bug IDs and withdrawal text]
    Prepare --> Commit[Commit the Bodhi transaction]
    Commit --> Messages[Publish existing Fedora Messaging events]
    Commit --> Bugs[Post withdrawal comments on eligible linked Bugzilla bugs]
```

The notification covers an explicit withdrawal. Bodhi also calls the lower-level `Update.unpush()` when it moves an edited build set back through testing. That call bypasses the API transition check. The Bugzilla side effect is a comment describing the Bodhi update. An update with zero linked bugs results in zero Bugzilla calls.

The row lock makes a second concurrent PostgreSQL request read the state after the first transaction commits. It sees `unpushed` and skips Bugzilla delivery. The lock releases at commit, before any network request to Bugzilla. The finalizer receives plain IDs and text and can send the comments without reading the update again. Delivery runs synchronously and uses the existing Bugzilla client's best-effort behavior. An interruption after commit or an outage can still prevent a comment from reaching Bugzilla.

## Verification log

- The Codespace could reach the Docker engine. Podman and `ansible-playbook` were absent from its `PATH`, so I used the repository's Fedora 44 Docker CI image.
- The CI runner requires Click in the Python interpreter that launches it. Installing Click into `/tmp/bodhi-ci-venv` worked. The default `python3` still could not import it. Invoking `/tmp/bodhi-ci-venv/bin/python` directly fixed the interpreter mismatch.
- The baseline run built `bodhi-ci/f44` and passed `test_request_after_unpush`. The CI job exited with code 1 because the one-test run hit 33.02% coverage against the full-suite threshold of 98%. Focused verification used `--no-cov`. Full-suite verification uses the repository threshold.
- The agent initially could not reach the Docker socket from its sandbox. The first regression run used the authorized Docker call. Later runs used the full access granted in the conversation.
- The regression failed before the fix with `[]` at the Bugzilla assertion. The first run after the fix reached three bug IDs, because the fixture's new update inherits bug `12345` when it obsoletes an older update. The assertion now checks the actual linked IDs, verifies that both explicitly requested bugs are present, and compares every recorded call. The focused run then passed all 17 selected cases. I subsequently added the row lock and the failed-commit cleanup test for final verification.
- Final focused run on Fedora 44 passed all 18 selected cases. Ruff lint and formatting, Flake8, pydocstyle, and `git diff --check` passed.
- A temporary PostgreSQL 17 check used two sessions that both read the update in `testing`. The first request acquired the row lock. The second blocked on it, then read `unpushed` after the first committed. The application sent exactly one mocked Bugzilla comment. The first attempt at this check stopped during fixture setup because SQLAlchemy requires `unique()` for a result that eagerly loads collections. Adding `unique()` let the check reach the two requests. The temporary PostgreSQL container was removed after each run.
- The full client suite passed 249 tests at 99.32% coverage. The full message suite passed 30 tests at 99.33% coverage. Both met their 99% thresholds.
- The first full server run finished at 96.37% coverage after two mounted source files were edited during the run. The completed patch ran with the source held fixed and passed the coverage gate at 98.35%, with 1,733 passed and 2 skipped. The exploratory baseline comparison was stopped once the final run passed the gate.
- `diff-cover`, comparing the working tree with `origin/develop`, measured 100% line coverage for all 16 changed executable lines. The container's source path was mapped to the Codespace checkout in a temporary copy of the XML report, as Bodhi's CI does before invoking `diff-cover`.

### Follow-up review after the fork push

- The first implementation carried the live `Update` object across the commit. The normal SQLAlchemy session reloads its data on access after commit, so a concurrent edit could change the linked bug list before delivery. I reproduced this by swapping bug `12345` for `67890` just after commit. The original code sent to `67890`.
- The service regression test reproduced that failure against the pushed code before the production change. The fix captures the eligible bug IDs and exact message text while handling the unpush. The finalizer only sends that prepared data once commit succeeds.
- Added checks for no linked bugs, protected parent security bugs, rejecting unpush from `pending` and `stable`, revoking a pending testing request, and continuing to a second recipient when the first Bugzilla request fails. The existing checks still exercise multiple bugs, a repeated unpush, rollback, and commit failure.
- A separate PostgreSQL 17 check used Bodhi's real Bugzilla client and an isolated XML-RPC stub on loopback. A second database session changed the linked bug after commit, and the client sent the withdrawal comment to the original bug ID. Two overlapping requests still produced one comment. The first run reached the stub but the smoke script looked for the wrong field name in the received payload. I checked the installed client and corrected the assertion. The rerun verified the actual bug ID and comment text on the wire. No production Bugzilla instance or credentials were used.
- The follow-up Fedora 44 run passed 1,739 server tests with 2 skipped and 98.36% server coverage. The client and message suites passed another 279 tests. `diff-cover` measured 100% line coverage across all 20 changed executable lines compared with upstream commit `0c55b95f`. Ruff, Flake8, pydocstyle, and `git diff --check` passed.
- A focused rerun with `pytest -rs` confirmed the two skips were `test_correct_module_repo` and `test_module_repo_no_dnf_output`. Both check the fallback for environments without `libdnf5`, which is installed in the Fedora 44 image. All unpush tests ran.

## Reproduce in the Codespace

The Docker image is already available in the Codespace. This focused command reuses its installed system dependencies and mounts the current server code and tests read-only. `--network none` keeps external calls out of the run. `--no-cov` disables the suite-wide coverage gate for this subset.

```bash
docker run --rm --network none \
  -v "$PWD/bodhi-server/bodhi:/bodhi/bodhi-server/bodhi:ro" \
  -v "$PWD/bodhi-server/tests:/bodhi/bodhi-server/tests:ro" \
  bodhi-ci/f44 bash -ec '
    for module in bodhi-client bodhi-messages bodhi-server; do
      (cd "$module" && poetry install --only-root)
    done
    cd bodhi-server
    python3 -m pytest --no-cov -q \
      tests/services/test_updates.py::TestUpdatesService::test_unpush_comments_on_linked_bugs \
      tests/test_webapp.py
  '
```

To rebuild from the checkout and run the server suite with the project's CI runner, use the same virtual environment created earlier. The runner writes reports to `test_results/`.

```bash
/tmp/bodhi-ci-venv/bin/python devel/ci/bodhi-ci unit -r f44 -m bodhi-server
```

## PR draft for after review

**Title** · Notify linked Bugzilla bugs when an update is unpushed

An explicit unpush updates the Bodhi status and publishes a Fedora Messaging event. Bugzilla watchers currently receive no corresponding comment. This change captures eligible bug IDs during the unpush and sends each a withdrawal comment with the update ID and link after the transaction commits. The regression tests cover concurrent changes to the linked bugs, repeat requests, protected security bugs, and transaction and Bugzilla failures.

Fixes #6222.

The walkthrough is for local review. Before committing the PR, follow `docs/developer/index.rst` for DCO `Signed-off-by`, contributor attribution, and the `Assisted-by` acknowledgment for AI-authored code.
