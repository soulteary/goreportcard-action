# Go report workflow

The PR job runs both owned Actions with `commit: false` and released CLIs
(see the pinned wrapper SHAs and CLI versions in [CI](workflows/ci.yml)).
It replaces the primary Linux Go test/coverage invocation and reuses its profile
for existing coverage artifacts/gates. Other OS matrices, release verification,
integration, benchmarks and fuzz workflows retain their distinct checks.

Reports run on pushes to main and master, tags, published releases and
`workflow_dispatch`. A separate job may commit the five stable reports in
one report commit, only if the tested commit still equals the default branch
head. Older release tags and non-default manual refs retain downloadable reports
without overwriting the current branch. PRs never enter that write job. Protected
branches can reject writeback; no PAT, bypass, or force-push is used.

Test directory: `.`. Packages: `./check/... ./cmd/...`.
Race detector: `true`. Additional args: `-count=1 -coverpkg=./...`.
Coverage floor: `95%` (zero records a baseline).
Per-package floor: `0%`.
Quality-score floor: `0%`.
Raw profiles/test logs are artifacts, never committed.

Local `uses: ./` smoke tests intentionally exercise the Action under development;
they are development tests rather than floating production Action references.
Patch coverage reuses the Linux test artifact and retains its 90% changed-line gate.

Published releases query actual tag-push report runs for the tested commit. A successful tag run prevents duplicate tests; missing, active, failed, cancelled, or skipped runs allow the release event to generate reports. This covers skipped commits and releases whose tag push produced no workflow event. API lookup errors fail the gate rather than silently assume a report exists. Stable report-only artifacts explicitly restore `.github` on download; mixed report/document artifacts retain repository hierarchy.

Before generation the job removes only its known generated reports and raw result directory, so failed producers cannot upload stale checked-in evidence. Artifact names include the run attempt. The write token already prevents recursive workflow triggers, so report commits omit CI skip annotations that could suppress a later release tag.
