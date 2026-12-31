# Muse Glimmer 1.5 30B recipes for Tessera

<!-- banner:start -->
![Muse Glimmer 1.5 30B recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running Muse Glimmer 1.5 30B with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1 session | 8 sessions | Prefill, 32K | Context | KV tokens |
|---|---|---|---|---|---|---|
| 1x&nbsp;DGX&nbsp;Spark | [k3](#1x-dgx-spark-muse-glimmer-15-30b-k3) | **140.4** | **260.0** | **1,782** | 1M | 14,155,776&nbsp;fp8 |
| 1x&nbsp;RTX&nbsp;PRO&nbsp;6000 | [k4](#1x-rtx-pro-6000-muse-glimmer-15-30b-k4) | **430.6** | **749.6** | **4,872** | 1M | 10,616,832&nbsp;fp8 |

Speeds are tok/s. One session writes code. With more sessions, the number is the total of all of them. Prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

These recipes need tesserax 0.8.26 or newer (or a build from `kindlingai/tessera` `main` at commit `711d35061` or later):

```bash
npm install -g @kindlingai/tessera@0.8.26
```

Then copy the command for your hardware. The first start downloads the EXLR8 weights and the DFlash-2 speculative drafter.

<!-- recipes:start -->
### 1x DGX Spark: Muse Glimmer 1.5 30B k3

[![Muse Glimmer 1.5 30B k3 on 1x DGX Spark: 140.4 tok/s for one session, 260.0 tok/s in total for 8 sessions, 1,782 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x.svg)](dgx-spark-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/muse-glimmer-1.5-30b-exlr8-tessera#cfcbb847e17badbf761f549faba0a521ef6a0f9b serve
```

Tested: 2026-12-29 with tesserax main 711d35061. 5-minute soak (2 sessions) finished 64 requests with no errors, zero swap growth, and at least 8.35 GiB free at full 14.16M KV pool (75.18 GiB free during 16x64K load test, 85.61 GiB during soak). RealMark 1,570.2 (A), BusinessMark Light 99.78% (6 of 6, 0 API errors).

**[Recipe and full results](dgx-spark-1x/)**

### 1x RTX PRO 6000: Muse Glimmer 1.5 30B k4

[![Muse Glimmer 1.5 30B k4 on 1x RTX PRO 6000: 430.6 tok/s for one session, 749.6 tok/s in total for 8 sessions, 4,872 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-1x.svg)](rtx-pro-6000-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/muse-glimmer-1.5-30b-exlr8-tessera#edfa9c6afdda4bd75fd774955c3169b168b625a5 serve
```

Tested: 2026-12-31 with tesserax 0.8.26 (0f7f0a84). 5.5-minute soak (4 sessions) finished 942 requests at 603.59 tok/s total with no errors or loops (+100 MiB VRAM), leaving at least 11.65 GiB free at full 10.62M FP8 KV pool (66.27 GiB free during soak). RealMark 3,068.6 (A), BusinessMark Light 100.00% (6 of 6, 0 API errors), BusinessMark 24x3 15 of 24 solved and 97.02% quality (72 of 72, 0 API errors).

**[Recipe and full results](rtx-pro-6000-1x/)**
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `muse-glimmer-1.5-30b` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "muse-glimmer-1.5-30b", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
## Answer quality

### BusinessMark

[![BusinessMark results](docs/businessmark.svg)](https://github.com/kindlingai/businessmark/blob/main/leaderboard/LEADERBOARD.md)

[BusinessMark](https://github.com/kindlingai/businessmark) gives the model office jobs such as bookkeeping and booking calls. The strictest number is the first one: a job counts only when all 3 tries are right. These are our own 24x3 BusinessMark runs (FP8 KV, xhigh reasoning, default sampling, tesserax 0.8.26). EXLR8 k4 (hardware-agnostic quality run matching the 1x RTX PRO 6000 recipe) finished 72 of 72 runs with 0 API errors and 0 unsafe runs (15 of 24 solved, 97.02% quality, 90.3% prefix cache hit across 87.11M prompt tokens). EXLR8 k3 on 1x DGX Spark finished 72 of 72 runs with 0 API errors and 0 unsafe runs (14 of 24 solved, 96.59% quality, 90.3% prefix cache hit across 84.04M prompt tokens, 4.55 speculative tokens accepted per step). On BusinessMark Light (6 jobs), EXLR8 k4 scored 100.00% and EXLR8 k3 scored 99.78%.

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1, 2 and 4 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

[![QuantMark fidelity against bits per weight](docs/weights.svg)](https://kindlingai.github.io/quantmark/models/muse-glimmer-30b/)

| Weights | EXLR8 k4 | EXLR8 k3 |
| --- | --- | --- |
| Used on | 1x RTX PRO 6000 (default), 1x DGX Spark (quality option) | 1x DGX Spark (default) |
| Bits per weight | 5.16 | 4.26 |
| Loaded size | 17 GiB | 14 GiB |
| **Fidelity** | **99.1%** | **96.4%** |
| in code | 99.4% | 97.7% |
| in agent work | 98.1% | 93.2% |
| in long text | 99.1% | 96.9% |
| in reasoning | 99.8% | 99.2% |
| in prose | 99.2% | 96.6% |

[QuantMark](https://github.com/kindlingai/quantmark) compares each quantization with the original model, word by word. A fidelity of 100% means the same predictions. It scores the weight files in a reference engine, so it does not include the effect of a compressed KV cache.

**What the names mean.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. k4 uses 4-bit trellis coding (5.16 effective bpw including BF16 embeddings and INT4 head, 16.74 GiB) and k3 uses 3-bit trellis coding (4.26 effective bpw, 13.81 GiB).

**Which one to pick.** EXLR8 k4 is the default on 1x RTX PRO 6000 (430.6 code / 596.9 structured / 985.3 C=16 tok/s, 10.62M FP8 KV across 16 sessions, 100% BusinessMark Light, 15 of 24 BusinessMark 24x3 solved). EXLR8 k3 is the default on 1x DGX Spark (140.4 code / 218.1 structured / 260.0 C=8 tok/s, 14.16M FP8 KV across 16 sessions, 99.78% BusinessMark Light).
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/muse-glimmer-1.5-30b-exlr8](https://huggingface.co/kindlingai/muse-glimmer-1.5-30b-exlr8)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files and model weights are Apache-2.0.
