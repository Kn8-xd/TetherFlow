---
name: tetherflow-review
description: Review proposed TetherFlow changes for regressions against repository architecture, contracts, and existing tests.
---

# Review TetherFlow Changes

Read `ARCHITECTURE.md` and the current README or module README for the affected area; code and the current README take precedence over stale design-history notes. Inspect the complete diff and trace changed behavior through its public contract and callers.

Check module ownership and one-way boundaries, config access through `config_loader.py`, mock support, clear `TF-*` failures, and clean lifecycle behavior where relevant. Look for hardcoded machine-specific paths, device IDs, ports, or model names. Use `tests/run_all.py` as the hermetic regression entrypoint when execution is requested or needed to establish a finding; do not require hardware for ordinary review.

Report actionable findings first, ordered by severity, with file/line and the concrete regression or violated invariant. Include relevant test evidence and remaining uncertainty. If there are no findings, say so and note what was reviewed; do not make edits as part of a review.
