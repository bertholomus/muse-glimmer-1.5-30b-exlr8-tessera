# Muse Glimmer 1.5 30B on one RTX PRO 6000

Runs Muse Glimmer 1.5 30B EXLR8 k4 with 10,616,832 tokens of FP8 KV shared by up to 16 sessions (up to 1M context per session). Uses INT8 dense activations, host-resident embeddings, and the adaptive MXFP8 DFlash-2 speculative drafter. Text only.

## Run it

You need one NVIDIA RTX PRO 6000 Blackwell (96 GB VRAM), about 30 GB free on disk, and tesserax 0.8.26 or newer.

The main [README](https://github.com/bertholomus/muse-glimmer-1.5-30b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./rtx-pro-6000-1x serve
```

The first start downloads about 22.0 GiB (`k4` weights plus the DFlash-2 assistant drafter). Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

1x NVIDIA RTX PRO 6000 Blackwell (96 GB, 325 W stock), tesserax 0.8.26 (`0f7f0a84`), 2026-12-31, default model sampling, clean cold boot.

| Test | Result |
|---|---|
| One session, code | 430.6 tok/s |
| One session, prose | 136.0 tok/s |
| One session, structured output | 596.9 tok/s |
| 2 / 4 / 8 sessions, total | 383.7 / 474.0 / 749.6 tok/s |
| Reading an 8K / 32K / 128K / 256K prompt | 4,597 / 4,872 / 5,142 / 4,579 tok/s |

At 16 concurrent sessions, aggregate decode reached 985.3 tok/s (single-session aggregate 223.2 tok/s). The run passed all four correctness checks (count to 200 at 728.5 tok/s, 128K needle lookup at 131,257 tokens, prefix cache reuse, and clean character output). All 112 of 112 `sm_120a` kernels compiled with zero spills and an 18.79 GB boot-calibrated GPU weight footprint (`tesserax size --boot`).

## Load test and quality

Tested on 2026-12-31 with tesserax 0.8.26 (`0f7f0a84`) and 10,616,832 tokens of FP8 KV across 16 sessions.

- A 5.5-minute 4-session soak finished 942 of 942 requests at 603.59 tok/s total with zero errors, zero loops, and flat VRAM (+100 MiB). GPU memory stayed at least 66.27 GiB free during the soak, with 11.65 GiB headroom at full 10.62M FP8 KV allocation.
- RealMark scored 3,068.6 (Grade A) across 1, 2, and 4 sessions (2,479.2 / 3,222.7 / 3,616.4) with 112 of 112 forced-tool probes passing and zero API errors.
- BusinessMark (24 jobs, 3 runs each, `xhigh` reasoning, 4 sessions, hardware-agnostic EXLR8 k4 FP8 KV quality run) finished 72 of 72 runs with zero API errors, zero unsafe runs, and 0.0% hard failures. It solved 15 of 24 jobs (`pass^3`), passed 61 of 72 runs (84.7%), and scored 97.02% (±1.19%) quality (90.3% prefix cache hit across 87.11M prompt tokens).
- BusinessMark Light scored 100.00% (6 of 6 passed, zero API errors).
- Cold anonymous Hugging Face pull (30 s) and the coding-agent API suite passed with zero hard errors.
