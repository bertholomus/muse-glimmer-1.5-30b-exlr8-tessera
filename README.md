# Muse Glimmer 1.5 30B on a 256 GB Mac Studio

Runs Muse Glimmer 1.5 30B EXLR8 k4 with 12,582,912 tokens of lossless BF16 KV shared by up to 16 sessions (up to 1M context per session). Uses Metal 4 BF16 compute, INT8 dense activations, and the adaptive INT4 DFlash-2 speculative drafter. Text only.

## Run it

You need a Mac Studio with Apple M5 Ultra and 256 GB of unified memory, about 30 GB free on disk, and tesserax 0.8.27 or newer.

The main [README](https://github.com/bertholomus/muse-glimmer-1.5-30b-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./mac-studio-256gb serve
```

The first line raises the macOS open-file limit so loading all weight files never hits "Too many open files".

The first start downloads about 22.0 GiB (`k4` weights plus the DFlash-2 assistant drafter). Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

1x Apple M5 Ultra (256 GB unified memory, Metal 4), tesserax 0.8.27 (`bb820b51`), 2026-12-31, default model sampling, clean cold boot.

| Test | Result |
|---|---|
| One session, code | 296.0 tok/s |
| One session, prose | 98.1 tok/s |
| One session, structured output | 462.6 tok/s |
| 2 / 4 / 8 sessions, total | 264.4 / 291.6 / 430.7 tok/s |
| Reading an 8K / 32K / 128K / 256K prompt | 2,584 / 2,051 / 1,855 / 1,430 tok/s |

At 16 concurrent sessions, total decode reached 493.4 tok/s (single-session aggregate 163.6 tok/s, TTFT 150 to 152 ms, 69.5% drafter acceptance). The run passed all four correctness checks (count to 200 at 594.8 tok/s, 128K needle lookup at 131,258 tokens, prefix cache reuse, and clean character output). Fast-path lowering had zero fallbacks, and boot-calibrated device memory measured 26.71 GB (`tesserax size --boot`) with zero swapouts across all stages.

## Load test and quality

Tested on 2026-12-31 with tesserax 0.8.27 (`bb820b51`) and 12,582,912 tokens of BF16 KV across 16 sessions.

- A 5-minute 4-session soak finished 346 of 346 requests at 222.36 tok/s total with zero errors, zero loops, and zero swapouts. Wired memory kept 55.43 GiB of headroom at the full 12M BF16 KV pool.
- RealMark scored 2,117.0 (Grade A) across 1, 2, and 4 sessions (1,659.6 / 2,316.9 / 2,467.6), completing 16 of 16 tasks per level with 99.6% prefix cache hits and zero API errors.
- BusinessMark Light scored 99.65% with 6 of 6 tasks solved (99.71% task weighted mean, speed score 106.6, zero API errors, and 0.0% hard failures).
- Cold anonymous Hugging Face pull and the coding-agent API suite (33 of 33 raw, 11 of 11 Claude Code, 11 of 11 Pi) passed with zero hard errors.
