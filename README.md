# Muse Glimmer 1.5 30B on one DGX Spark

Runs Muse Glimmer 1.5 30B EXLR8 k3 with 14,155,776 tokens of FP8 KV shared by up to 16 sessions (up to 1M context per session). Uses INT8 dense activations and the adaptive INT4 DFlash-2 speculative drafter. Text only.

## Run it

You need one NVIDIA DGX Spark (128 GB unified memory), about 25 GB free on disk, and tesserax 0.8.26 or newer.

The main [README](https://github.com/bertholomus/muse-glimmer-1.5-30b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./dgx-spark-1x serve
```

The first start downloads about 19.0 GiB (`k3` weights plus the DFlash-2 assistant drafter). Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

1x NVIDIA DGX Spark (GB10, 128 GB), tesserax main 711d35061, 2026-12-29, default model sampling, clean cold boot.

| Test | Result |
|---|---|
| One session, code | 140.4 tok/s |
| One session, prose | 49.1 tok/s |
| One session, structured output | 218.1 tok/s |
| 2 / 4 / 8 sessions, total | 145.0 / 150.9 / 260.0 tok/s |
| Reading an 8K / 32K / 128K / 256K prompt | 1,662 / 1,782 / 1,619 / 1,418 tok/s |

The run passed all four correctness checks (count to 200 at 229.4 tok/s, 128K needle lookup, prefix cache reuse, and clean character output) with 92 of 92 zero-spill `sm_121a` kernels.

## Load test and quality

All tests used 14,155,776 tokens of FP8 KV across 16 sessions (`kv:initial_rows = 262144` lazy KV growth). The speed table and the full BusinessMark ran on tesserax main `711d35061`. The soak, needle test, RealMark and BusinessMark Light ran on 2026-12-29 on our own test build, made shortly before the same kernel changes merged. Those changes are in tesserax 0.8.26.

- A 5-minute 2-session soak finished 64 of 64 requests at 79.94 tok/s total with zero errors, zero swap growth, and at least 85.61 GiB free memory.
- A 16-session 64K needle test passed 16 of 16 at 1,744.3 tok/s aggregate prefill with at least 75.18 GiB free memory; at full 14.16M KV pool allocation, `tesserax size` leaves 8.35 GiB headroom (`116.98 GB` needed).
- RealMark scored 1,570.2 (Grade A) across 1, 2, and 4 sessions with 48 of 48 forced-tool probes passing and zero API errors.
- BusinessMark (24 jobs, 3 runs each, `xhigh` reasoning, 4 sessions) finished 72 of 72 runs with zero API errors and zero unsafe runs. It solved 14 of 24 jobs (`pass^3`), passed 62 of 72 runs (86.1%), and scored 96.59% (±0.90%) quality at 22.8 speed (29.8 output tok/s, 90.3% prefix cache hit, 4.55 speculative tokens accepted per step).
- BusinessMark Light scored 99.78% (6 of 6 passed, zero API errors; EXLR8 k4 scored 100.00%).
- Cold anonymous Hugging Face pull and the 33-test raw API suite passed with zero hard errors.
