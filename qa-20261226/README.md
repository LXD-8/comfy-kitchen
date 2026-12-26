# QA cards — 2026-12-26 (performance rows restored)

Terminal cards for `Comfy-Org/comfy-kitchen` #298, #270, #297 and #275, refreshed
for the final heads. Each card is rendered from a target-test and a full-suite
run, a dispatch/decline probe, and (for #270/#297/#275) a fresh on-machine
eager-vs-metal benchmark. Every number on the cards comes from the logs saved
next to the generator in the audit workspace; nothing is hand-typed.

Environment: macOS 27.4 · Apple M5 Max (arm64) · Python 3.12.13 · torch 2.15.0
(MPS available) · pytest 9.2.0.

| PR | Final head | Target tests | Full suite (`tests/`) | Image (sha256) |
|----|------------|--------------|-----------------------|----------------|
| #298 | `a26f84ae1beea7b9ab7fc0864c5295ab4b529791` | `tests/test_input_act.py` → 21 passed in 0.93s | 913 passed, 4797 skipped in 68.51s | `298-input-act-eager.png` (`664ffb6033f50307acb851115e38ff4583ebacd0d2a7bde36388e09cb8fefd25`) |
| #270 | `6bb5bacf8020edc992ebe369abd8f733dcf635a7` | `tests/test_input_act.py tests/test_mps_adaln.py` → 40 passed in 1.01s | 932 passed, 4797 skipped in 68.91s | `270-mps-adaln.png` (`7da0007347519a7e4812e48debcd05ddcaa146bfe5fea16ddcbcf91118588950`) |
| #297 | `ee043383979ffc7dec9b0f9ae7b3befffc00d90d` | `tests/test_input_act.py tests/test_mps_adaln.py tests/test_mps_rope.py` → 135 passed in 1.39s | 1027 passed, 4797 skipped in 68.97s | `297-mps-rope.png` (`18051979124bb555bd8052819eb77dfc1ae2d54edd58b23cd72f429d42df5ccb`) |
| #275 | `65ed6a879356f47f6bffae1a4033c137c013fff3` | `tests/test_input_act.py tests/test_mps_adaln.py tests/test_mps_rope.py tests/test_mps_input_act.py` → 151 passed in 1.66s | 1043 passed, 4797 skipped in 69.35s | `275-mps-input-act.png` (`df0c50a00d081fb49e3e5c6b1eda502483e6ab0f09717e51fee601dd973a50fa`) |

## Performance (re-measured on this machine, 2026-12-26 21:54–21:56 JST)

Measured from each clean final-head clone with
`PYTHONPATH=$PWD /tmp/ck298-venv/bin/python bench_qa_perf.py --pr <n> --out …`.
"eager" is the reference chain (`comfy_kitchen.backends.eager`) running on MPS
tensors; "metal" is the public `ck.*` entry point dispatching to the registered
`mps` backend (the selected backend is asserted to be `mps`). Two independent
processes, each with 5 warmup calls then 5 rounds x 25 calls per path with
`torch.mps.synchronize()` around every timed call; the card shows the median of
the 10 per-round medians. Outputs are checked for shape/dtype and max-abs
difference before the timing is used.

| PR | op (bf16) | shape | eager ms | metal ms | speedup | parity max abs diff |
|----|-----------|-------|----------|----------|---------|---------------------|
| #270 | `adaln` | B2 N8321 W3072 | 4.53 | 0.71 | 6.4x | 0.0469 |
| #270 | `rms_adaln` | B2 N8321 W3072 | 7.91 | 0.61 | 12.9x | 0.0625 |
| #297 | `apply_rope` | B2 N8321 H24 D128 | 6.09 | 1.03 | 5.9x | 0.015625 |
| #297 | `apply_rope_split_half` | B2 N8321 H24 D128 | 6.04 | 1.01 | 6.0x | 0.015625 |
| #275 | `swiglu` | 16642x4096 | 0.87 | 0.59 | 1.5x | 0 |
| #275 | `situ` | 16642x4096 | 4.72 | 0.83 | 5.7x | 0.125 |

- MPS timings drift run to run. Both passes are within ~10% of each other; the
  absolute milliseconds are lower than the earlier cards (e.g. RoPE eager 29 ms
  → 6.1 ms, metal 4.5 ms → 1.0 ms) while the speedup ratios are in the same
  range. The cards show this round's measured values; the PR authors' original
  benchmark sentences are left as written.
- `swiglu` measured 1.5x here (not parity): eager 0.87 ms vs metal 0.59 ms in
  both passes (1.47x / 1.48x).
- #298 has no performance row: its head registers no `mps` backend, so there is
  nothing to compare.

## Notes

- The mps backend registers 2 entries at #270's head, 18 at #297's head and 19 at
  #275's head (measured through `comfy_kitchen.list_backends()` — see the cards).
- #298's full-suite result is the run on its own final head (913 passed / 4797
  skipped). The 920 passed / 5060 skipped log in the audit workspace is from a
  separate tree that merged a newer `upstream/main` (commit `bdf8c68`), not from
  this head, and is not used.
