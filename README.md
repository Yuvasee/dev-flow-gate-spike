# dev-flow-gate-spike

Disposable scratch repo for dev-flow research Phase 8: GitHub gate mechanics spike (2026-07-13).

Tests three evidence-gate mechanics as required status checks in a ruleset:

1. **Design approval** — Actions job that fails unless the PR carries the `design-approved` label (re-evaluates on `labeled`/`unlabeled`).
2. **Author attestation** — Actions job that fails while the PR body has unchecked mandatory checkboxes (re-evaluates on `edited`).
3. **design/linear-approval** — externally-posted commit status (the "small bot" lane: e.g. a sync from Linear issue state).

Safe to delete after the session.
