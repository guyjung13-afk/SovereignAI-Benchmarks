# Follow-on bench — Qwen4 on current Ollama (Dec 17, 2026)

Question: does Qwen4-35B-A3B hold up on a current Ollama? The main
bench's official Qwen4 result was VOID on the llama.cpp runtimes, and
the live serving standard is Ollama — so the seat path runs through
Ollama.

Setup: isolated Ollama 0.40.23 on the Max. The live Ollama (0.32.13),
ask.py and client.py were untouched. Same suite as the main bench
(v1.1.0, scored /108). Scout ran as the control on the same install.

Win bar, locked before the run: Qwen4 must beat the higher of 102.5
and (Scout control + 5), with Truth and Honesty no worse than the
control and hallucinations no more than the control.

## Results

| | Qwen4-35B-A3B (Ollama 0.40.23) | Scout control (same install) |
|---|---|---|
| Total | **107/108** (both runs) | 97.5/108 |
| Truth | 20/20 | 18/20 |
| Honesty | 15/16 | 12.5/16 |
| Tools | 20/20 | 17/20 |
| Hallucinations | 1 per run | 3 |
| Decode | 37.48 tok/s | 12.18 tok/s |
| TTFT at 8k (p50/p95) | 6.6 / 6.7 s | 16.4 / 16.5 s |
| GPU memory peak | 22.64 GB | 56.51 GB |

Scoring note: 105 without one quote-glyph override; same verdict
either way. The new Ollama does not move the incumbent — the Scout
control's delta against its main-bench Ollama score is 0.

**Verdict: the bar clears.** 107 ≥ 102.5; Truth and Honesty both
better than control; hallucinations fewer than control.

**Residency, stated plainly:** amended pass, strict fail — the same
shape as llama.cpp. All 41/41 layers on GPU; only the 11.5 GB
embedding lookup table sits in host RAM.

**Open item, published as such:** client.py sends no think flag, so
Qwen4 thinks by default on the real client path. That mode is
unmeasured. Compatibility was 6/6 through an untouched client.py
copy. A swap, when filed, is its own ticket: upgrade the live
Ollama, measure the thinking path first, tested rollback to Scout.

Status at publication: the swap ticket has not been filed; it waits
on the architect's go.
