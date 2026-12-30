# Muse Glimmer 1.5 30B recipes for Tessera

<!-- banner:start -->
![Muse Glimmer 1.5 30B recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running Muse Glimmer 1.5 30B with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1<br>session | 8<br>sessions | Prefill,<br>32K | Context | KV tokens |
|---|---|---|---|---|---|---|
| 1x&nbsp;DGX&nbsp;Spark | [Muse Glimmer 1.5 30B k3](#1x-dgx-spark-muse-glimmer-15-30b-k3) | **140.4** | **260.0** | **1,782** | 1M | 14,155,776&nbsp;fp8 |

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

[BusinessMark](https://github.com/kindlingai/businessmark) gives the model office jobs such as bookkeeping and booking calls. The strictest number is the first one: a job counts only when all 3 tries are right. This is our own 24x3 BusinessMark run on 1x DGX Spark with this repo's EXLR8 k3 recipe (FP8 KV, xhigh reasoning, default sampling, tesserax main 711d35061). All 72 runs finished with 0 API errors and 0 unsafe runs (90.3% prefix cache hit across 84.04M prompt tokens, 4.55 speculative tokens accepted per step). On BusinessMark Light (6 jobs), EXLR8 k3 scored 99.78% and EXLR8 k4 scored 100.00%.

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1, 2 and 4 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

[![QuantMark fidelity against bits per weight](docs/weights.svg)](https://kindlingai.github.io/quantmark/models/muse-glimmer-30b/)

| Weights | EXLR8 k3 | EXLR8 k4 |
| --- | --- | --- |
| Used on | 1x DGX Spark | 1x DGX Spark (quality option) |
| Bits per weight | 4.26 | 5.16 |
| Loaded size | 14 GiB | 17 GiB |
| **Fidelity** | **96.4%** | **99.1%** |
| in code | 97.7% | 99.4% |
| in agent work | 93.2% | 98.1% |
| in long text | 96.9% | 99.1% |
| in reasoning | 99.2% | 99.8% |
| in prose | 96.6% | 99.2% |

[QuantMark](https://github.com/kindlingai/quantmark) compares each quantization with the original model, word by word. A fidelity of 100% means the same predictions. It scores the weight files in a reference engine, so it does not include the effect of a compressed KV cache.

**What the names mean.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. k3 uses 3-bit trellis coding (4.26 effective bpw including BF16 embeddings and INT4 head, 13.81 GiB) and k4 uses 4-bit trellis coding (5.16 effective bpw, 16.74 GiB).

**Which one to pick.** EXLR8 k3 is the default on 1x DGX Spark (140.4 code / 218.1 structured / 260.0 C=8 tok/s, 99.78% BusinessMark Light, 14.16M FP8 KV across 16 sessions). EXLR8 k4 is available as a higher-fidelity option (0.0104 KL, 100% BusinessMark Light).
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/muse-glimmer-1.5-30b-exlr8](https://huggingface.co/kindlingai/muse-glimmer-1.5-30b-exlr8)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files and model weights are Apache-2.0.
