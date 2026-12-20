# Experiment register

All experiments start **untested**. Use the detailed criteria in [the study](../DESIGN.md). Start with a small plaintext synthetic control before adding a candidate provider. Do not wait for a missing mount driver to test the independent pieces.

| ID | Experiment | Evidence |
| --- | --- | --- |
| T1 | Unlock and isolation | A/B separation, denied stale sessions and unauthorized reads |
| T2 | Playback and seeking | Byte and timestamp comparisons, latency distribution, temporary writes |
| T3 | Protected index | Recovery of committed rows, integrity checks and sidecar inspection |
| T4 | Option C | Separate outcomes for mock processing and isolated ComfyUI, plus cleanup checks |
| T5 | Lock and crash | Held handles, refusal to claim a false lock, restart behavior |
| T6 | Independent recovery | Manifest comparison, interrupted restore, collision and corruption handling |

Use a new directory under `.local/runs/` for each run. Track harness source separately from its outputs. Never check in raw data or secrets.
