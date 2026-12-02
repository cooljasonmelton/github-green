---
skill: debug
workspace: .ulta/user/2026-12-02-monday-schedule-reliability
status: ready
source: local Git history, workflow source, focused tests, and GitHub Actions documentation
updated: 2026-12-02
render_input: .ulta/user/2026-12-02-monday-schedule-reliability/.cache/debug-report.yaml
rendered_at: 2026-12-02
authored_after_render: true
---

# Debug report — Scheduled daily commits have reportedly failed on Mondays; one verified missed Chicago contribution day occurred on 2026-11-30.

- Skill: debug
- Next route: execute after user approval, or inspect GitHub Actions run history to validate the reported Monday pattern

## Expected behavior
At least one commit should land on the default branch for each America/Chicago calendar day.

## Reproduction
- Inspect daily commits: git log shows `daily: 2026-11-30 (attempt 1)` was authored at 2026-12-01T03:50:54Z, or 2026-11-30 21:50:54 America/Chicago.
- The following commit, `daily: 2026-12-01 (attempt 2)`, was authored at 2026-12-01T07:00:31Z, leaving no commit authored on the 2026-11-30 contribution day.

## Evidence
- .github/workflows/daily.yml runs three schedule triggers and exits later attempts once data/last-run.json records the current Chicago date.
- The workflow derives DATE from the time the delayed runner starts; it does not check or create a missing preceding Chicago date.
- The workflow already uses an emergency heartbeat after content-generation failure and one rebase/push retry, so neither content availability nor a first push rejection can prevent a commit by itself.
- GitHub documents that scheduled workflow events can be delayed under high Actions load.
- Focused workflow test confirms the three scheduled attempts and current empty-commit path.

## Root cause
The verified gap is consistent with a delayed GitHub scheduled event crossing the Chicago midnight boundary. The recovery logic only retries the date at the time each run begins, so a late event creates the new day instead of recovering yesterday. The local repository cannot prove the user's claimed count of three or establish a Monday-only pattern because GitHub Actions run logs are unavailable here.

## Resolution
No product-code change in diagnosis mode. Recommended hardening is (1) add a late-day retry and an explicit missed-date recovery path that commits the missing Chicago date with a deliberate, Chicago-day author timestamp; (2) surface job failures separately from provider outages; and (3) use an independent external monitor/manual dispatch for the only protection against GitHub dropping every scheduled event.

## Verification
- Read .github/workflows/daily.yml, scripts/emergency-heartbeat.js, src/emergency-heartbeat.js, src/reliability.js, and test/daily-workflow.test.js.
- Ran git log and git show for the relevant commits; verified the 2026-11-30 entry was authored after the day boundary in America/Chicago.
- Reviewed current GitHub Actions documentation for timezone-aware schedules and the documented risk of high-load schedule delays.
- Unable to inspect the individual GitHub Actions failures because the GitHub CLI is not installed in this workspace and no run IDs or logs were supplied.


## Prose-pass ownership

Once the first prose pass edits this Markdown, set `authored_after_render: true` in the
front matter above. `.ulta/user/2026-12-02-monday-schedule-reliability/.cache/debug-report.yaml` may drift from this document and must not be
re-rendered on top of it. Deliberate regeneration writes a temporary candidate that a
human merges into this file.
