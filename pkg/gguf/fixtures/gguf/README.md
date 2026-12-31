# Synthetic GGUF fixtures for the artifact-loader tests

Generated, not hand-assembled, and not a model: every payload byte is deterministic filler
(`(seed*31 + i*17 + j*7) & 0xFF`). Generator: `ops/gguf-fixtures/gen_gguf.py` in the KVPIN repo;
`manifest.json` here is that generator's own output, so the rows the tests assert are the rows the
files were built from. Total: 76,605 bytes across nine files.

The first five are GGUF v3 with `general.alignment = 32`; the four added on 2026-12-31 use other
alignments deliberately, because what they pin cannot be expressed at 32 (see the last section). Their
tensor offsets satisfy what
`inspect_strict` demands: each tensor starts at `align_up(prev_end, alignment)`, starting at 0.
That padding is written as real zero bytes, which is why `tiny.gguf` is 704 bytes rather than 656.

| File | Bytes | table @ | data @ | sha256 (first 16) | What it pins |
|---|---|---|---|---|---|
| `tiny.gguf` | 704 | 160 | 288 | `e511fef69a55fa3c` | a whole artifact: 3 tensors, payload present |
| `tiny_split_p0.gguf` | 420 | 242 | 320 | `9cf1bab2dbc88f98` | part 0 of 2: declares `split.count/no/tensors.count` |
| `tiny_split_p1.gguf` | 544 | 194 | 256 | `024f8113c5f01cb3` | part 1 of 2: **no `general.architecture`**, the shape the real multi-part artifacts have |
| `tiny_cut_table.gguf` | 170 | 160 | 288 | `b0ced447274b8047` | tensor table cut 10 bytes into the first descriptor |
| `tiny_short_data.gguf` | 296 | 160 | 288 | `8e6e917dbee142e5` | table complete, payload cut to 8 bytes |
| `tiny_far_p0.gguf` | 320 | 242 | 288 | `47a37c959247549d` | part 0 of the window-boundary pair: its row **is** inside the loader's first window (the control) |
| `tiny_far_p1.gguf` | 65,824 | 194 | 65,536 | `a06913205a79c8ab` | part 1 of that pair: `general.alignment = 65536`, so its only row starts one byte past the window |
| `tiny_unpadded_tail.gguf` | 4,164 | 160 | 4,096 | `ea93a25051255e07` | whole artifact whose last row ends exactly at end of file, 68 bytes past a 4096 boundary |
| `tiny_unpadded_short.gguf` | 4,163 | 160 | 4,096 | `6c9c67f9f717e2b1` | the same file with one declared byte removed: still refused |

Tensor rows (all fixtures that hold the full set, from `manifest.json`):

| Name | `elem_type` | dims | offset | `byte_len` |
|---|---|---|---|---|
| `w_f32` | 0 (F32) | [8] | 0 | 32 |
| `w_q8` | 8 (Q8_0) | [64] | 32 | 68 |
| `w_q4k` | 12 (Q4_K) | [512] | 128 | 288 |

Element sizes come from `block_layout`: F32 4 B/elem, Q8_0 34 B per 32 elems, Q4_K 144 B per 256.
The type **ids** are not folklore: they are `enum ggml_type` in `ggml.h` at the oracle rev, which this
session diffed against `block_layout` (F32 0, F16 1, Q8_0 8, Q4_K 12, `GGML_TYPE_COUNT = 43`).
An earlier draft of these fixtures declared `w_f32` as id 1 (F16) and the test caught it: the parser
returned `byte_len` 16 where the file carried 32.

Real artifacts are **not** in this directory: their tensor tables and weights are third-party data.
The compiled reader's verdict on a real artifact is a build-lane measurement, described in
`ENGINE-PLAN.md` and the M1 receipts, run against a metadata window that never enters git.

## What the last four are for

Two properties cannot be expressed at `alignment = 32` with fixtures small enough to track:

* **A row past the loaded window.** The loader reads a *leading* window: `LOAD_WINDOW_MIN` (64 KiB)
  first, doubled only while the table needs more, capped at `LOAD_WINDOW_MAX` (64 MiB). Every fixture
  under 64 KiB is swallowed whole, so the arm "this row is not in memory" had never run. `tiny_far_p1`
  sets `general.alignment = 65536`, which is simultaneously `MAX_ALIGNMENT` in `gguf.blood` (the largest
  value the parser accepts, and a power of two) and `LOAD_WINDOW_MIN` in `gguf_load.blood`, so
  `data_offset` lands on 65,536 and the row starts at the first byte the window does not contain. 65,824
  bytes tracked instead of a 64 MiB file, at a value the code itself declares rather than one invented
  for the test.
* **A file that ends where its last row ends.** `general.alignment` governs where each tensor *starts*;
  it does not require the data section to end on an aligned boundary, and real artifacts do not end that
  way: measured on the operator's Qwen4-35B-A3B PLE artifact (alignment 4096, one tensor), the last row
  finishes exactly at end of file - 3,088 bytes short of an aligned end. `tiny_unpadded_tail` is that
  shape at 4 KiB; `tiny_unpadded_short` is the same file one byte short, so the corrected rule cannot
  become "stop checking".
