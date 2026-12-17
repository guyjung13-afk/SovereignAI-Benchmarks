# SovereignAI Benchmarks

Public record of the local-AI benchmarks run by
[SovereignAI](https://sovereignai.llc) — one person, one box, and one
AI, measured in the open.

Our standing rule: **every benchmark we run gets published** — models,
voice, vision, anything — wins and losses alike, failures retained,
hashes pinning the run. This repository is the data behind the
write-ups on our [Research and Development page](https://sovereignai.llc/research).
It is our contribution back to the builders doing it for the love of
the game, not for the profit.

## The machine

A single AMD Ryzen AI Max+ 395 box with 128 GB of unified memory
(MINISFORUM MS-S1 MAX, Radeon 8060S). Everything below ran on this
one machine, locally. No cloud models, no cloud data.

## What's here

### `bench-2026-12-16/` — the first full bench

Five models × four runtimes (Ollama, llama.cpp Vulkan, llama.cpp
ROCm, Lemonade) under one pre-registered agent suite (v1.1.0, 54
items, scored out of 108). The win bar was locked and hashed before
the first model call.

- `REPORT.md` — the full report: method, per-cell results, failures,
  and the reasoning behind every ruling.
- `results.json` — the machine-readable results.

Headline (total /108 · decode tokens/sec):

| Model | Ollama | Vulkan | ROCm | Lemonade |
|---|---|---|---|---|
| Qwen4-35B-A3B | — (see below) | 107 · 46.4* | 107 · 39.8* | 105 · 45.4* |
| Qwen3.8-27B | 104 · 12.2 | 105 · 12.4 | 104 · 12.7 | 105 · 25.8 |
| Gemma 26B-A4B | 103 · 63.7 | 103.5 · 54.9 | 104 · 49.6 | 104 · 55.1 |
| Scout (incumbent) | 97.5 · 12.5 | 83 · 17.3 | 82 · 14.8 | 83 · 17.2 |
| Inkling-2-Mini | 92 | 88 | 80 | — |

\* Qwen4's llama.cpp numbers are **amended** scores. Its official
result under the strict residency gate is **VOID** on all three
runtimes: all layers sit on the GPU, but an ~11.5 GB embedding lookup
table lives in host memory by design. We publish the void and the
amended score side by side — both truths, one page. The report
explains the gate and the ruling in full.

Other findings, in brief: the incumbent's deficit is the model, not
the harness (its tool calls collapse off Ollama, 17/20 → 3/20);
Qwen3.8's slowness is memory-bandwidth physics, and speculative
decoding (MTP) roughly doubles it at no quality cost; Lemonade is not
an Ollama drop-in. Standing runtime ruling: **Ollama is the live
serving standard; llama.cpp (Vulkan) is the reference bench.**

### `bench-2026-12-17-qwen4-ollama/` — the follow-on

Does Qwen4 hold up on a current Ollama? Isolated Ollama 0.40.23, live
stack untouched, Scout run as control on the same install, win bar
locked before the run (beat the higher of 102.5 and control + 5;
Truth/Honesty no worse than control; hallucinations no more).

- `RESULTS.md` — the verified summary.
- `dewey-report.txt` — the bench lead's report, verbatim.

**Result: the bar clears.** Qwen4 scored **107/108 on both runs**
(Truth 20/20, Tools 20/20, 1 hallucination) against the Scout
control's 97.5 — at 37.5 tokens/sec (control: 12.2) and 22.6 GB of
GPU memory (control: 56.5). Residency: amended pass, strict fail —
same shape as llama.cpp. One open item, published as such: the real
client path sends no think flag, so Qwen4's thinking mode there is
unmeasured. A swap is a separate ticket with a tested rollback, and
as of Dec 17, 2026 it has not been filed.

## Method, in brief

- One suite, fixed scoring script; the few hand-judged answers were
  graded blind.
- Win bars are pre-registered — written down and hashed before the
  first model call, never adjusted after.
- Failures stay in the record: voided runs, server crashes, and empty
  answers are reported, not deleted.
- Suite SHA-256:
  `4f2a2bc8d6ad77129922f95a8dc0147842fdc1ce3a186ba981606b20c5015755`
- System prompt SHA-256:
  `3f87d6429f488c8426703eba83a55bf91a5d67571a5c808299cceb250fd75f2d`

## What is not here

Raw prompts and model outputs stay private. A sanitized equivalent
of the suite is in preparation and will be added to this repository
when it is ready. Charts live with the write-up on the
[Research and Development page](https://sovereignai.llc/research).

## License

MIT — see `LICENSE`. Reuse the method, the data, and the discipline
freely; attribution appreciated.
