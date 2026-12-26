# QA cards — 2026-12-26

Refreshed terminal cards for `Comfy-Org/comfy-kitchen` #298, #270, #297 and #275.
Each card was rendered from a target-test and a full-suite run on the PR's final
head, plus a small dispatch/decline probe measured on that same head.

Environment: macOS 27.4 · Apple M5 Max (arm64) · Python 3.12.13 · torch 2.15.0 (MPS) · pytest 9.2.0
Commands were run from each head clone as
`PYTHONPATH=$PWD /tmp/ck298-venv/bin/python -m pytest <paths> -q -p no:benchmark`.

| PR | Final head | Target tests | Full suite (`tests/`) | Image (sha256) |
|----|------------|--------------|-----------------------|----------------|
| #298 | `a26f84ae1beea7b9ab7fc0864c5295ab4b529791` | `tests/test_input_act.py` → 21 passed in 0.93s | 913 passed, 4797 skipped in 68.51s | `298-input-act-eager.png` (`664ffb6033f50307acb851115e38ff4583ebacd0d2a7bde36388e09cb8fefd25`) |
| #270 | `6bb5bacf8020edc992ebe369abd8f733dcf635a7` | `tests/test_input_act.py tests/test_mps_adaln.py` → 40 passed in 1.01s | 932 passed, 4797 skipped in 68.91s | `270-mps-adaln.png` (`82c3c2758a4dbef67564333bed188521a5fdc418124aadf227065c9c345f6795`) |
| #297 | `ee043383979ffc7dec9b0f9ae7b3befffc00d90d` | `tests/test_input_act.py tests/test_mps_adaln.py tests/test_mps_rope.py` → 135 passed in 1.39s | 1027 passed, 4797 skipped in 68.97s | `297-mps-rope.png` (`01fda8b8cdee6ee7714f909a60473663ca5faab8037ff1fd6b72aa55566311ac`) |
| #275 | `65ed6a879356f47f6bffae1a4033c137c013fff3` | `tests/test_input_act.py tests/test_mps_adaln.py tests/test_mps_rope.py tests/test_mps_input_act.py` → 151 passed in 1.66s | 1043 passed, 4797 skipped in 69.35s (0:01:09) | `275-mps-input-act.png` (`1cbd79f6211d9ececc3ca0005a5e198c6ebc53162d74aada90f47b6495c41764`) |

Notes:
- The mps backend registers 2 entries at #270's head, 18 at #297's head and 19 at #275's head
  (measured through `comfy_kitchen.list_backends()` — see the cards).
- Performance numbers from the PR descriptions were not re-measured here, so the cards
  carry no timings; they show only the test results and dispatch/decline facts measured
  in this round.
- #298's full-suite result is the run on its own final head (913 passed / 4797 skipped).
  The 920 passed / 5060 skipped log in the audit workspace is from a separate tree that
  merged a newer `upstream/main` (commit `bdf8c68`), not from this head, and is not used.
