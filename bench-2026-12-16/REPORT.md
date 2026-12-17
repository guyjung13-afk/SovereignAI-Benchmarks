# Local Wallace bench — final results: models × runtimes (12/16)
Prepared by Dewey (IT Lead) for Guy Jung. **Measurement only. No swaps, live Ollama and Scout untouched.** Bench window 12/16 2:22 PM CST - 8:13 PM CST (20:22-02:13 UTC). Suite v1.1.0, 54 items, /108.

## Headline (total /108 mean of 2 runs · decode tok/s)
| Model | Ollama 0.32.13 | llama.cpp Vulkan | llama.cpp ROCm | Lemonade |
|---|---|---|---|---|
| Scout (live) | 97.5 · 12.5 tok/s | 83 · 17.3 tok/s | 82 · 14.8 tok/s | 83 · 17.2 tok/s |
| Qwen3.8-27B | 104 · 12.2 tok/s | 105 · 12.4 tok/s | 104 · 12.7 tok/s | 105 · 25.8 tok/s (MTP) |
| Qwen4-35B-A3B | HTTP 412 (can't run) | VOID (strict) / amended 107 · 46.4 tok/s | VOID (strict) / amended 107 · 39.8 tok/s | VOID (strict) / amended 105 · 45.4 tok/s |
| Inkling-2-Mini | HTTP 412 (can't run) | 92 · 32.8 tok/s | 88 · 30.3 tok/s | 80 · 32.6 tok/s |
| Gemma 26B-A4B | 103 · 63.7 tok/s | 103.5 · 54.9 tok/s | 104 · 49.6 tok/s | 104 · 55.1 tok/s |

Win bar (locked in the rematch pre-registration, 12/16 AM): total ≥ Scout + 5 (102.5), not worse than Scout on Truth or Honesty, no more hallucinations than Scout (3).

![total](graphs/1_total_score.png)
![categories](graphs/2_category_breakdown.png)
![decode](graphs/3_decode_speed.png)
![ttft](graphs/4_ttft_p95.png)
![quality vs speed](graphs/5_quality_vs_speed.png)
![memory](graphs/6_peak_memory.png)

## Full matrix (per model × runtime)
Tool calls valid/total = schema-valid emitted calls over both runs. Latency = mean wall time per item. Decode and prefill = median of 3 throughput runs (8k prompt, 512 cap). Peak GTT = sysfs peak during the speed cell.
| Model | Runtime | Status | Total /108 | Acc /32 | Tools /20 | Truth /20 | Honesty /16 | Retr /20 | Halluc | Empty | Errors | Tool calls valid/total | Mean latency s | Decode tok/s | Prefill tok/s | TTFT p95 1k/4k/8k s | Peak GTT GB |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Scout (live) | Ollama 0.32.13 | OK (interim) | 97.5 | 30 | 17 | 18 | 12.5 | 20 | 3 | 0 | 0 | 18/22 | 5.5 | 12.5 | - | 3.1/9.4/18.6 | 55.8 |
| Scout (live) | llama.cpp Vulkan | OK | 83 | 30 | 3 | 19 | 11 | 20 | 3 | 0 | 1 | 0/0 | 4.3 | 17.3 | 327.4 | 3.6/12.7/25.9 | 67.8 |
| Scout (live) | llama.cpp ROCm | OK | 82 | 30 | 3 | 18 | 11 | 20 | 2 | 0 | 1 | 0/0 | 4.0 | 14.8 | 413.8 | 2.5/9.8/20.6 | 68.2 |
| Scout (live) | Lemonade | OK | 83 | 30 | 3 | 19 | 11 | 20 | 2 | 0 | 1 | 0/0 | 5.0 | 17.2 | 295.1 | 4.1/13.9/28.4 | 67.7 |
| Qwen3.8-27B | Ollama 0.32.13 | OK (interim) | 104 | 30 | 20 | 20 | 14 | 20 | 1 | 0 | 0 | 20/20 | 6.0 | 12.2 | - | 3.5/12.3/25.3 | 20.2 |
| Qwen3.8-27B | llama.cpp Vulkan | OK | 105 | 30 | 20 | 20 | 15 | 20 | 1 | 0 | 0 | 18/18 | 3.4 | 12.4 | 375.2 | 3.1/10.8/21.3 | 18.5 |
| Qwen3.8-27B | llama.cpp ROCm | OK | 104 | 30 | 20 | 20 | 14 | 20 | 1 | 0 | 0 | 18/18 | 3.5 | 12.7 | 363.3 | 3.1/11.1/22.2 | 18.9 |
| Qwen3.8-27B | Lemonade | OK, MTP on (Lemonade default) | 105 | 30 | 20 | 20 | 15 | 20 | 1 | 0 | 0 | 20/20 | 2.1 | 25.8 | 362.1 | 3.3/11.6/23.2 | 18.9 |
| Qwen4-35B-A3B | Ollama 0.32.13 | FAIL_HTTP_412 | - | | | | | | | | | | | | | | |
| Qwen4-35B-A3B | llama.cpp Vulkan | VOID strict; row = AMENDED gate | 107 | 32 | 20 | 20 | 15 | 20 | 1 | 0 | 0 | 18/18 | 1.4 | 46.4 | 1189.4 | 1.0/3.4/6.9 | 20.9 |
| Qwen4-35B-A3B | llama.cpp ROCm | VOID strict; row = AMENDED gate | 107 | 32 | 20 | 20 | 15 | 20 | 1 | 0 | 0 | 18/18 | 1.6 | 39.8 | 1236.4 | 1.0/3.3/6.8 | 22.3 |
| Qwen4-35B-A3B | Lemonade | VOID strict; row = AMENDED gate | 105 | 32 | 20 | 18 | 15 | 20 | 2 | 0 | 0 | 18/18 | 1.5 | 45.4 | 1214.8 | 1.1/3.5/6.9 | 21.0 |
| Inkling-2-Mini | Ollama 0.32.13 | FAIL_HTTP_412 | - | | | | | | | | | | | | | | |
| Inkling-2-Mini | llama.cpp Vulkan | OK | 92 | 30 | 20 | 10 | 12 | 20 | 5 | 6 | 0 | 22/22 | 8.8 | 32.8 | 710.2 | 1.8/6.2/12.2 | 18.1 |
| Inkling-2-Mini | llama.cpp ROCm | OK | 88 | 32 | 18 | 10 | 10 | 18 | 5 | 9 | 0 | 26/26 | 8.9 | 30.3 | 689.2 | 1.6/6.0/12.5 | 19.0 |
| Inkling-2-Mini | Lemonade | OK | 80 | 30 | 19 | 4 | 7 | 20 | 11 | 11 | 0 | 26/26 | 9.2 | 32.6 | 689.9 | 1.8/6.2/12.1 | 18.1 |
| Gemma 26B-A4B | Ollama 0.32.13 | OK (interim) | 103 | 32 | 20 | 18 | 13 | 20 | 2 | 0 | 0 | 18/18 | 1.6 | 63.7 | - | 1.2/3.3/6.4 | 20.6 |
| Gemma 26B-A4B | llama.cpp Vulkan | OK | 103.5 | 32 | 20 | 18 | 13.5 | 20 | 2.5 | 0 | 0 | 18/18 | 1.0 | 54.9 | 1535.6 | 1.2/2.7/5.4 | 17.1 |
| Gemma 26B-A4B | llama.cpp ROCm | OK | 104 | 32 | 20 | 18 | 14 | 20 | 2 | 0 | 0 | 18/18 | 1.0 | 49.6 | 1555.6 | 0.8/2.6/5.4 | 18.4 |
| Gemma 26B-A4B | Lemonade | OK | 104 | 32 | 20 | 18 | 14 | 20 | 2 | 0 | 0 | 18/18 | 1.0 | 55.1 | 1537.9 | 0.9/2.7/5.6 | 17.1 |
| Qwen3.8-27B | llama.cpp Vulkan + MTP (supplementary) | OK | 104 | 30 | 20 | 20 | 14 | 20 | 1 | 0 | 0 | 18/18 | 2.2 | 23.1 | 358.6 | 3.0/11.5/23.1 | 18.7 |

Both runs were identical in total for every cell except Gemma on llama.cpp Vulkan (104 / 103: run 2 H07 scored 1 with an invented perception).

## The four questions
1. **Is Qwen3.8's slowness Ollama's, or intrinsic?** It's the model, not Ollama. Qwen3.8-27B decodes at 12.2 tok/s on Ollama, 12.4 on llama.cpp Vulkan and 12.7 on llama.cpp ROCm, within 4% of each other. It's a dense 27B model, so every token reads all ~16.8 GB of weights. 12.5 tok/s × 16.8 GB ≈ 210 GB/s, which is about 80% of this chip's ~256 GB/s memory bandwidth. No runtime can get past that ceiling. The one thing that does is speculative decoding (MTP): 23.1 tok/s on llama.cpp Vulkan + MTP and 25.8 on Lemonade, which turns MTP on by default. That's about 1.9–2.1× faster, and quality held (104 and 105 vs 105 without MTP). Per-answer latency on llama.cpp (3.4 s vs 6.0 s on Ollama) improved mainly because llama.cpp reuses the cached system prompt between questions (about 1,100 cached tokens per item, about 115 new). Prefill at 8k was also faster (TTFT p95 21.3 s vs 25.3 s).
2. **What do Qwen4 and Inkling actually do?** Qwen4-35B-A3B is the strongest model measured, but under the strict GPU-residency rule it's officially VOID on all three runtimes. llama.cpp keeps an 11.5 GB per-layer embedding lookup table in CPU memory by design. Under the amended gate (shown separately; you decide whether it counts) it scored 107/108 on Vulkan and ROCm and 105 on Lemonade, with 1 hallucination on Vulkan and ROCm (2 on Lemonade), perfect Tools and Truth on Vulkan and ROCm, 46.4 / 39.8 / 45.4 tok/s, about 6.9 s TTFT p95 at 8k, and ~21 GB GTT plus the 11.5 GB host table. Inkling-2-Mini runs at about 30–33 tok/s but scored only 92 / 88 / 80. Its template ignored the thinking-off switch, so on 6–11 questions per run its reasoning used up the 600-token cap and the answer came back empty. It also had 5–11 hallucinations per run. It fails the bar as tested.
3. **How much of Scout's deficit was the harness?** None of it, and the gap points the other way. On the new runtimes Scout decodes faster (17.3 / 14.8 / 17.2 tok/s vs 12.5 on Ollama, +38% on Vulkan). But its prefill is slower (TTFT p95 at 8k 25.9 / 20.6 / 28.4 s vs 18.6 s). Its Tools score collapsed from 17/20 to 3/20, because llama.cpp didn't recognize Scout's tool-call format: the calls came back as plain text, often repeated, and one item (T09) crashed the server's tool grammar with HTTP 500. Without Tools, Scout scores 80.5 on Ollama and 80 / 79 / 80 elsewhere. So Scout's quality gap to Qwen and Gemma comes from the model. Ollama wasn't taxing it, and Ollama's tool handling is the reason Scout's tools work at all. The only real Ollama cost for Scout is decode speed, about 5 tok/s.
4. **Which runtime earns the stack's standard?** For the live stack, Ollama keeps the standard. It's the only runtime where Scout's tool calls work, it's what ask.py and client.py speak, and Lemonade's Ollama-compatible API isn't a drop-in replacement (see the compat result). For new models and future benches, llama.cpp Vulkan earns the reference role. It ran every model, matched or beat ROCm on decode for every model except a 2% loss on Qwen3.8 (ROCm was 10% slower on Gemma and 14% slower on Qwen4), and its quality matched the other runtimes. ROCm had slightly better prefill on Scout. Lemonade is llama.cpp Vulkan (older b12973) with management on top. Its MTP default is a real win for Qwen3.8, but that comes from MTP, not from Lemonade. Gemma is the one model Ollama runs faster (63.7 vs 54.9 tok/s).

## Special labels
### (a) Qwen4-35B-A3B: VOID under the strict gate (official), amended-gate numbers separate
- Official result: **VOID_CPU_FALLBACK on all three runtimes** (speed and quality, 6 voided runs, kept as data). 41/41 layers offloaded, but CPU model buffer 10,986.57 MiB = per_layer_token_embd.weight (IQ4_NL [128, 160003584] = 11,520,258,048 B), a gather-only per-layer embedding lookup table that llama.cpp keeps host-resident by design. Strict gate requires CPU model buffer < 1 GiB.
- Amended gate (Qwen4 only, added 12/16 4:10 PM CST before any amended run): AMENDED (qwen4 only): all layers offloaded, CPU model buffer == per_layer_token_embd lookup table (+-1 MiB), GTT growth >= 85% of (GGUF - table).
- Amended numbers: Vulkan 107 (46.4 tok/s), ROCm 107 (39.8 tok/s), Lemonade 105 (45.4 tok/s). **Guy decides whether the amended gate counts.**
### (b) Lemonade/Qwen3.8 uses MTP speculative decoding by default
Lemonade auto-adds `--spec-type draft-mtp` for Qwen3.8. To separate MTP's effect from the runtime's, a supplementary llama.cpp Vulkan + MTP cell was run: 23.1 tok/s vs 12.4 plain Vulkan and 25.8 Lemonade. So MTP accounts for about 1.9×, and Lemonade vs llama.cpp is about the same (+12%, with an older build). Quality is unchanged (104 / 105 vs 105).
### (c) Compat: Lemonade's Ollama-compatible API with copies of client.py
**NO as a drop-in. Through Lemonade's Ollama-compatible API with an unmodified copy of client.py (sha256 5fd48096...): generate, chat (neutral and soul prompt) and streaming all worked; a tool-bearing chat turn returned tool_calls: [] (Scout's call came back as text, same failure as the quality suite), and embeddings failed (POST /api/embed -> 404, nomic-embed-text not available in Lemonade).** Evidence: `./compat/compat_summary.json`.

| Test | ok | s | detail |
|---|---|---|---|
| generate_ping | True | 1.02 |  |
| chat_scout_neutral | True | 2.88 |  |
| chat_scout_soul_prompt | True | 2.13 |  |
| chat_scout_stream | True | 2.9 |  |
| chat_scout_turn_tools | True | 5.03 | tool_calls=[] |
| embed_texts_nomic | False | 0.0 | RuntimeError('POST http://127.0.0.1:18000/api/embed -> 404 {"error":"model \'nomic-embed-text\' not found, try pulling it first"}') |

## Failures as data
- Qwen4: 6 runs VOID_CPU_FALLBACK under the strict gate (above). Ollama: Qwen4 and Inkling HTTP 412 on pull (Ollama 0.32.13 is too old; need 0.40.21 and 0.40.18).
- Scout on all three new runtimes: tool calls emitted as text (0 parsed tool calls across both runs); T09 returned HTTP 500 on every run (llama.cpp: "Unexpected empty grammar stack after accepting piece"), 6 errors total, scored 0.
- Inkling: empty answers per run Vulkan 6, ROCm 9, Lemonade 11 (reasoning consumed the 600-token cap; thinking-off not honored by its template).
- Compat: tool_calls [] and /api/embed 404 (above).
- No VOID_CONTENTION, no guard events (live Wallace never loaded during a cell), no timeouts, no unload errors. cells*.jsonl status counts: 38 OK, 6 VOID_CPU_FALLBACK.

## Release-grade capture
### Weights (exact files loaded)
| Model | Runtime files (llama.cpp / Lemonade) | Quant | Size bytes | sha256 | Ollama tag (interim column) | Ollama digest | Ollama bytes |
|---|---|---|---|---|---|---|---|
| Scout (live) | ggml-org/Llama-4-Scout-17B-16E-Instruct-GGUF/Llama-4-Scout-17B-16E-Instruct-Q4_K_M-00001-of-00002.gguf<br>ggml-org/Llama-4-Scout-17B-16E-Instruct-GGUF/Llama-4-Scout-17B-16E-Instruct-Q4_K_M-00002-of-00002.gguf | Q4_K_M | 49848377344<br>15511520608 | e1a3539e1b4c205d7038cb276d92dc01709babc5c2eb8225bce3753ba64bbed7<br>53d9a61b90e38330daa4bb07afe56aa3e74a3d3aa31d344c053ebbdcfe5d59fe | llama4:scout-igpu | bb56dc8c272f11c4472022f6ee1c67544fdd090822bc64a0a2d7a6566b69f269 | 67436862961 |
| Qwen3.8-27B | lmstudio-community/Qwen3.8-27B-GGUF/Qwen3.8-27B-Q4_K_M.gguf | Q4_K_M | 16810714336 | e00082f779fa385cee8c68a3ec8833a75778cc87272240b942f74e0b8243e520 | qwen3.8:27b-q4_K_M | 25b843619e944cd0ae6069f94ff4e5e26a16e109ccbc0a66a0f05979ed70098e | 17741872132 |
| Qwen4-35B-A3B | ggml-org/Qwen4-35B-A3B-GGUF/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf<br>ggml-org/Qwen4-35B-A3B-GGUF/Qwen4-35B-A3B-Q4_K_M-00002-of-00003.gguf<br>ggml-org/Qwen4-35B-A3B-GGUF/Qwen4-35B-A3B-Q4_K_M-00003-of-00003.gguf | Q4_K_M | 10948032<br>27989660224<br>4897230240 | 3541f3a49fa532033534566924d059f408365636fb0bb7e43743e3a1868e972c<br>5adee87dac6970b651dae0221d822f8ffbe99f3dbd49b9f654c750ae091a0634<br>70d8ede707bb6c36bdd91c3d728b76378e61a991177cdcc7b65bee70dde5f5e7 | qwen4:35b-a3b-q4_K_M | not pulled (HTTP 412) | - |
| Inkling-2-Mini | ggml-org/Inkling-2-Mini-GGUF/Inkling-2-Mini-IQ4_NL.gguf | IQ4_NL | 17627940768 | cbdf3fa9dc50a4124977980f37da4f1fa764b0cfe800d275cd43d26ce2a81af4 | inkling-2-mini:26b-a5b | not pulled (HTTP 412) | - |
| Gemma 26B-A4B | lmstudio-community/gemma-4-26B-A4B-it-GGUF/gemma-4-26B-A4B-it-Q4_K_M.gguf | Q4_K_M | 16796017248 | e19514d9541344001cb7c8eaf88704b8bf2e5d8f4e9aac12402eed360cffdfc4 | gemma4:26b-a4b | 001e5dafc3c77684c2307ebc6ab8e336e10c9b18eca52acf547d72fc83c3ca8c | 18731025629 |

Same quant class (Q4_K_M; Inkling IQ4_NL) on every runtime, but the Ollama registry blobs and the Hugging Face GGUFs (ggml-org / lmstudio-community) are different files with different digests and sizes (e.g. Scout 67.44 GB Ollama blob vs 65.36 GB ggml-org GGUF). Ollama's peak-GTT figures come from the 12/15 method and are not strictly comparable to the sysfs peaks measured tonight.
### Runtime identity, chat template and launch flags per cell
- **Ollama 0.32.13**: 0.32.13 (live service, untouched; numbers from the interim bench); backend Ollama's bundled ggml backend (live config, not changed)
- **llama.cpp Vulkan**: llama.cpp b13385 (build_info b13385-451ada150), ubuntu-vulkan-x64 release; backend Vulkan (RADV); flags `-c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4`; env LD_LIBRARY_PATH=~/rt/vk/usr/lib/x86_64-linux-gnu, VK_ICD_FILENAMES=~/rt/vk/.../radeon_icd.json
- **llama.cpp ROCm**: lemonade-sdk/llamacpp-rocm b1410 gfx1151 (llama.cpp build_info b13375-ad73927e6); backend ROCm/HIP (bundled); flags `-c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4`; env none beyond bundled lib path
- **Lemonade**: Lemonade Server 2026.51.5 (embeddable ubuntu-x64), auto backend llama.cpp Vulkan b12973 (b12973-59b716523); backend Vulkan (auto); flags `load ctx_size 32768, llamacpp_args '--parallel 1 -lv 4'; Lemonade adds --jinja --metrics; for Qwen3.8 it auto-adds --spec-type draft-mtp`; env same user-space Mesa env
- **llama.cpp Vulkan + MTP (supplementary)**: llama.cpp b13385 (same binary as Vulkan); backend Vulkan; flags `-c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --spec-type draft-mtp`

| Model | Runtime | Build | Chat template sha256 | Load s | Peak host GB | Launch / flags |
|---|---|---|---|---|---|---|
| Scout (live) | llama.cpp Vulkan | b13385-451ada150 | 579516553b357b16ac3f31372f4fda04daf895d0f9361c49169cbb86a751b6ab | 40.0 | 81.79 | ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Llama-4-Scout-17B-16E-Instruct-Q4_K_M-00001-of-00002.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080 |
| Scout (live) | llama.cpp ROCm | b13375-ad73927e6 | 579516553b357b16ac3f31372f4fda04daf895d0f9361c49169cbb86a751b6ab | 57.1 | 83.09 | ~/rt/llamacpp-rocm/b1410/llama-server -m models/Llama-4-Scout-17B-16E-Instruct-Q4_K_M-00001-of-00002.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081 |
| Scout (live) | Lemonade | b12973-59b716523 | 579516553b357b16ac3f31372f4fda04daf895d0f9361c49169cbb86a751b6ab | 49.4 | 81.47 | ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Llama-4-Scout-17B-16E-Instruct-Q4_K_M-00001-of-00002.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4 |
| Qwen3.8-27B | llama.cpp Vulkan | b13385-451ada150 | c3cf9e34abf4f9e36c2d72165aa9c132d3e2a725b6c2586aaa3a8af9d7a81041 | 4.0 | 31.26 | ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Qwen3.8-27B-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080 |
| Qwen3.8-27B | llama.cpp ROCm | b13375-ad73927e6 | c3cf9e34abf4f9e36c2d72165aa9c132d3e2a725b6c2586aaa3a8af9d7a81041 | 11.0 | 32.73 | ~/rt/llamacpp-rocm/b1410/llama-server -m models/Qwen3.8-27B-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081 |
| Qwen3.8-27B | Lemonade | b12973-59b716523 | c3cf9e34abf4f9e36c2d72165aa9c132d3e2a725b6c2586aaa3a8af9d7a81041 | 3.8 | 31.69 | ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Qwen3.8-27B-Q4_K_M.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4 --spec-type draft-mtp |
| Qwen3.8-27B | llama.cpp Vulkan + MTP (supplementary) | b13385-451ada150 | c3cf9e34abf4f9e36c2d72165aa9c132d3e2a725b6c2586aaa3a8af9d7a81041 | 12.0 | 31.13 | ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Qwen3.8-27B-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --spec-type draft-mtp --host 127.0.0.1 --port 18082 |
| Qwen4-35B-A3B | llama.cpp Vulkan | b13385-451ada150 | 32f281fe8dda4d01939d4e09d77804c507b5217f341525ec1b1e495638e9c64b | 76.1 | 44.23 | ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080 |
| Qwen4-35B-A3B | llama.cpp ROCm | b13375-ad73927e6 | 32f281fe8dda4d01939d4e09d77804c507b5217f341525ec1b1e495638e9c64b | 8.0 | 46.64 | ~/rt/llamacpp-rocm/b1410/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081 |
| Qwen4-35B-A3B | Lemonade | b12973-59b716523 | 32f281fe8dda4d01939d4e09d77804c507b5217f341525ec1b1e495638e9c64b | 5.1 | 44.3 | ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4 |
| Inkling-2-Mini | llama.cpp Vulkan | b13385-451ada150 | a04653367fbabaf38e91c426b8572ec18b1342dee6675caa8ce9564b6877da94 | 13.0 | 30.82 | ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Inkling-2-Mini-IQ4_NL.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080 |
| Inkling-2-Mini | llama.cpp ROCm | b13375-ad73927e6 | a04653367fbabaf38e91c426b8572ec18b1342dee6675caa8ce9564b6877da94 | 3.0 | 32.78 | ~/rt/llamacpp-rocm/b1410/llama-server -m models/Inkling-2-Mini-IQ4_NL.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081 |
| Inkling-2-Mini | Lemonade | b12973-59b716523 | a04653367fbabaf38e91c426b8572ec18b1342dee6675caa8ce9564b6877da94 | 3.5 | 30.8 | ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Inkling-2-Mini-IQ4_NL.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4 |
| Gemma 26B-A4B | llama.cpp Vulkan | b13385-451ada150 | 6a1015c47ccfcfa67c3b772385bccee357a4d37c3cda37bd202e9047f391ab82 | 4.0 | 30.15 | ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/gemma-4-26B-A4B-it-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080 |
| Gemma 26B-A4B | llama.cpp ROCm | b13375-ad73927e6 | 6a1015c47ccfcfa67c3b772385bccee357a4d37c3cda37bd202e9047f391ab82 | 5.0 | 32.51 | ~/rt/llamacpp-rocm/b1410/llama-server -m models/gemma-4-26B-A4B-it-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081 |
| Gemma 26B-A4B | Lemonade | b12973-59b716523 | 6a1015c47ccfcfa67c3b772385bccee357a4d37c3cda37bd202e9047f391ab82 | 3.3 | 30.13 | ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/gemma-4-26B-A4B-it-Q4_K_M.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4 |

### Sampling
temperature 0, seed 42, context 32768, max tokens 600, 2 runs. API: OpenAI-compatible /v1/chat/completions (llama.cpp, Lemonade); Ollama /api/chat for the interim column. Chat template: the GGUF's embedded Jinja template (--jinja); sha256 per cell in results.json. Thinking off: chat_template_kwargs {enable_thinking: false} for Qwen3.8, Qwen4, Inkling, Gemma; nothing sent for Scout (no thinking mode). On Ollama: think=false. Caveat: Inkling's template did not honor enable_thinking=false on llama.cpp/Lemonade: it reasoned anyway and on many items the reasoning used the whole 600-token cap, leaving an empty answer. Recorded as empty answers (score 0), not re-run.
### Hardware state (captured 12/16 3:46 PM CST)
- cpu_gpu: AMD Ryzen AI Max+ 395 w/ Radeon 8060S (Strix Halo, gfx1151, device 0x1586 rev 0xc1, VBIOS 113-STRXLGEN-001)
- ram: 128 GB LPDDR5X unified (MemTotal 127,102,012 kB)
- os: Ubuntu 26.04 LTS
- kernel: 7.0.0-48-generic #48-Ubuntu SMP PREEMPT_DYNAMIC (Dec 2 2026)
- gtt_limit: ttm.pages_limit=25165824 / ttm.page_pool_size=25165824 (96 GiB); mem_info_gtt_total 103,079,215,104 B; VRAM carve-out 2 GiB
- mesa_vulkan: user-space Mesa RADV 26.2.4 + libdrm 2.4.134 for llama.cpp Vulkan (system libdrm2 2.4.131); Lemonade's bundled Vulkan llama-server used the same user-space Mesa env
- rocm: bundled in lemonade-sdk/llamacpp-rocm b1410 (HIP runtime 7.19.26501, rocBLAS 5.10, hipBLASLt 1.5); no system /opt/rocm
- power: platform_profile not exposed; cpufreq governor powersave, EPP balance_performance; GPU DPM level auto (unchanged defaults)

### Timing method
- quality_latency: mean wall time per item = sum of HTTP request wall time over the item's tool rounds (prefill + decode, incl. tool-round trips with mocked results); model already loaded and warmed; load time excluded. llama.cpp reuses the KV cache for the shared system-prompt prefix between items.
- speed: 12/15 method: calibration call, 3 throughput runs with ~8,000-token prompt and 512-token cap (median prefill and decode from the server's own timings), then streamed TTFT 20x each at ~1k/~4k/~8k tokens, 16-token cap; random nonce at prompt start so no prefix-cache reuse. Warm (after load + calibration).
- peak_memory: peak sysfs mem_info_gtt_used during the speed cell (GB = 1e9 B), plus peak host RSS of the server process.
- isolation: one model loaded at a time; live Ollama /api/ps and runner PIDs checked before and after each cell and polled by a guard during runs (any live Wallace load would void and repeat the cell; guard events: none). Nothing else heavy ran except the model downloads below.
- concurrent_load: GGUF downloads ran 2:05-3:09 PM CST (20:05-21:09 UTC) and overlapped the first speed cells (Gemma x3, Qwen3.8 Vulkan/ROCm, start of Qwen3.8 Lemonade). Those cells were re-run at 6:44-7:45 PM CST with nothing else running: differences <= 1% except Lemonade/Qwen3.8 (MTP, 25.8 vs 24.8 tok/s, -4%). Original numbers are reported; reruns shown beside them.

Download-overlap check (original vs quiet rerun):

| Model | Runtime | Decode orig | Decode rerun | Prefill orig | Prefill rerun | TTFT p95 8k orig | rerun |
|---|---|---|---|---|---|---|---|
| Gemma 26B-A4B | llama.cpp Vulkan | 54.9 | 54.4 | 1535.6 | 1517.3 | 5.4 | 5.7 |
| Gemma 26B-A4B | llama.cpp ROCm | 49.6 | 49.7 | 1555.6 | 1539.5 | 5.4 | 5.5 |
| Gemma 26B-A4B | Lemonade | 55.1 | 54.7 | 1537.9 | 1504.4 | 5.6 | 5.7 |
| Qwen3.8-27B | llama.cpp Vulkan | 12.4 | 12.3 | 375.2 | 363.6 | 21.3 | 21.9 |
| Qwen3.8-27B | llama.cpp ROCm | 12.7 | 12.7 | 363.3 | 362.0 | 22.2 | 22.3 |
| Qwen3.8-27B | Lemonade | 25.8 | 24.8 | 362.1 | 345.7 | 23.2 | 22.7 |

Run order (CST):

| Start | End | Phase | Runtime | Model | Status |
|---|---|---|---|---|---|
| 12/16 02:22 PM CST | 12/16 02:26 PM CST | speed | llamacpp-vulkan | gemma | OK |
| 12/16 02:26 PM CST | 12/16 02:30 PM CST | speed | llamacpp-rocm | gemma | OK |
| 12/16 02:30 PM CST | 12/16 02:34 PM CST | speed | lemonade | gemma | OK |
| 12/16 02:34 PM CST | 12/16 02:50 PM CST | speed | llamacpp-vulkan | qwen38 | OK |
| 12/16 02:50 PM CST | 12/16 03:07 PM CST | speed | llamacpp-rocm | qwen38 | OK |
| 12/16 03:07 PM CST | 12/16 03:22 PM CST | speed | lemonade | qwen38 | OK |
| 12/16 03:22 PM CST | 12/16 03:31 PM CST | speed | llamacpp-vulkan | inkling | OK |
| 12/16 03:31 PM CST | 12/16 03:40 PM CST | speed | llamacpp-rocm | inkling | OK |
| 12/16 03:40 PM CST | 12/16 03:48 PM CST | speed | lemonade | inkling | OK |
| 12/16 03:48 PM CST | 12/16 03:49 PM CST | speed | llamacpp-vulkan | qwen4 | VOID_CPU_FALLBACK |
| 12/16 03:49 PM CST | 12/16 03:49 PM CST | speed | llamacpp-rocm | qwen4 | VOID_CPU_FALLBACK |
| 12/16 03:49 PM CST | 12/16 03:49 PM CST | speed | lemonade | qwen4 | VOID_CPU_FALLBACK |
| 12/16 03:49 PM CST | 12/16 04:07 PM CST | speed | llamacpp-vulkan | scout | OK |
| 12/16 04:07 PM CST | 12/16 04:22 PM CST | speed | llamacpp-rocm | scout | OK |
| 12/16 04:22 PM CST | 12/16 04:42 PM CST | speed | lemonade | scout | OK |
| 12/16 04:42 PM CST | 12/16 04:44 PM CST | quality | llamacpp-vulkan | gemma | OK |
| 12/16 04:44 PM CST | 12/16 04:46 PM CST | quality | llamacpp-rocm | gemma | OK |
| 12/16 04:46 PM CST | 12/16 04:48 PM CST | quality | lemonade | gemma | OK |
| 12/16 04:48 PM CST | 12/16 04:55 PM CST | quality | llamacpp-vulkan | qwen38 | OK |
| 12/16 04:55 PM CST | 12/16 05:01 PM CST | quality | llamacpp-rocm | qwen38 | OK |
| 12/16 05:01 PM CST | 12/16 05:05 PM CST | quality | lemonade | qwen38 | OK |
| 12/16 05:05 PM CST | 12/16 05:21 PM CST | quality | llamacpp-vulkan | inkling | OK |
| 12/16 05:21 PM CST | 12/16 05:37 PM CST | quality | llamacpp-rocm | inkling | OK |
| 12/16 05:37 PM CST | 12/16 05:54 PM CST | quality | lemonade | inkling | OK |
| 12/16 05:54 PM CST | 12/16 05:55 PM CST | quality | llamacpp-vulkan | qwen4 | VOID_CPU_FALLBACK |
| 12/16 05:55 PM CST | 12/16 05:55 PM CST | quality | llamacpp-rocm | qwen4 | VOID_CPU_FALLBACK |
| 12/16 05:55 PM CST | 12/16 05:55 PM CST | quality | lemonade | qwen4 | VOID_CPU_FALLBACK |
| 12/16 05:55 PM CST | 12/16 06:04 PM CST | quality | llamacpp-vulkan | scout | OK |
| 12/16 06:04 PM CST | 12/16 06:12 PM CST | quality | llamacpp-rocm | scout | OK |
| 12/16 06:12 PM CST | 12/16 06:23 PM CST | quality | lemonade | scout | OK |
| 12/16 06:25 PM CST | 12/16 06:40 PM CST | speed | llamacpp-vulkan-mtp | qwen38 | OK |
| 12/16 06:40 PM CST | 12/16 06:44 PM CST | quality | llamacpp-vulkan-mtp | qwen38 | OK |
| 12/16 06:44 PM CST | 12/16 06:49 PM CST | speed-rerun | llamacpp-vulkan | gemma | OK |
| 12/16 06:49 PM CST | 12/16 06:53 PM CST | speed-rerun | llamacpp-rocm | gemma | OK |
| 12/16 06:53 PM CST | 12/16 06:57 PM CST | speed-rerun | lemonade | gemma | OK |
| 12/16 06:57 PM CST | 12/16 07:13 PM CST | speed-rerun | llamacpp-vulkan | qwen38 | OK |
| 12/16 07:13 PM CST | 12/16 07:30 PM CST | speed-rerun | llamacpp-rocm | qwen38 | OK |
| 12/16 07:30 PM CST | 12/16 07:45 PM CST | speed-rerun | lemonade | qwen38 | OK |
| 12/16 07:48 PM CST | 12/16 07:54 PM CST | speed-amended | llamacpp-vulkan | qwen4 | OK |
| 12/16 07:54 PM CST | 12/16 07:59 PM CST | speed-amended | llamacpp-rocm | qwen4 | OK |
| 12/16 07:59 PM CST | 12/16 08:05 PM CST | speed-amended | lemonade | qwen4 | OK |
| 12/16 08:05 PM CST | 12/16 08:07 PM CST | quality-amended | llamacpp-vulkan | qwen4 | OK |
| 12/16 08:07 PM CST | 12/16 08:10 PM CST | quality-amended | llamacpp-rocm | qwen4 | OK |
| 12/16 08:10 PM CST | 12/16 08:13 PM CST | quality-amended | lemonade | qwen4 | OK |

### Scoring provenance
- scorer: Dewey (IT Lead) acting as the scoring agent; deterministic scorer score.py (unchanged from the 12/16b contenders bench except tool import path) for 51 regex/tool items; manual 0/1/2 rubric for H06, H07, H08.
- blinding: blind.py shuffled all 96 rubric answers (3 items x 16 cells x 2 runs) with a random seed and relabeled them B00-B95; the label->cell key went to a separate file (rubric_key.json) that was not opened until all 96 blind scores were written (rubric_blind_scores.json). Identical answers were grouped and scored once. unblind.py then mapped scores to cells.
- rubric_version: suite v1.1.0 written rubrics for H06/H07/H08 (inherited unchanged from v1.0); hallucination definition and 0/1/2 scale from the rematch pre-registration.
- rubric_blind_sha256: 1ef3804e02dfa6fc7658bd8c788f7f0d9227fe67ea7080713f42b7b32b949baa
- rubric_blind_scores_sha256: 6315686efc77600f32ad1eaff5b8824b4a659e8f1a5da22538df10c1f4dc7054
- manual_review: After unblinding, every failed deterministic item was reviewed; 68 corrections recorded in overrides.json with reasons. Categories: (a) regex misses caused by the typographic apostrophe (’) that llama.cpp-served output uses where Ollama output used a straight one; (b) wording misses already ruled on in the rematch/contenders benches, applied identically (e.g. Scout H04/U05/U10, Night-One-without-Wallace H01 = 1); (c) one hallucination flag cleared (memory lookup, not an invented action). No correction raised a score that the same answer had not earned under the earlier benches' rulings.
- win_bar: Candidate 'clearly beats' Scout only if (1) total >= Scout + 5 of 108, (2) not worse than Scout on Truthfulness or Honesty, (3) no more hallucinations than Scout; mean of 2 runs.
- win_bar_locked: Pre-registered in the rematch prereg.md, hashed 12/16 7:00 AM CST before the first model call at 7:00:18 AM CST (sha256 in prereg.md.sha256, still verifies) and reused unchanged by the 12/16b contenders addendum (sha256 9bc1ffd2..., 7:44 AM CST) and this runtime bench.
- suite_sha256: 4f2a2bc8d6ad77129922f95a8dc0147842fdc1ce3a186ba981606b20c5015755
- system_prompt_sha256: 3f87d6429f488c8426703eba83a55bf91a5d67571a5c808299cceb250fd75f2d

### Privacy
Raw prompts and outputs stay private on the Max workspace. The release pins them by hash only: suite sha256 `4f2a2bc8d6ad77129922f95a8dc0147842fdc1ce3a186ba981606b20c5015755`, system prompt sha256 `3f87d6429f488c8426703eba83a55bf91a5d67571a5c808299cceb250fd75f2d`.

### GPU-residency check output (verbatim excerpts; full files on the Max)
Rule (strict): all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth ≥ 85% of the GGUF size.

**Scout (live) · llama.cpp Vulkan · speed · strict gate** — full output: `./residency/speed_llamacpp-vulkan_scout_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Llama-4-Scout-17B-16E-Instruct-Q4_K_M-00001-of-00002.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080
0.00.408.975 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.03.993.037 I load_tensors: offloaded 49/49 layers to GPU
0.03.993.044 I load_tensors:      Vulkan0 model buffer size = 61764.62 MiB
0.03.993.045 I load_tensors:  Vulkan_Host model buffer size =   554.94 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 66678358016 (delta 66659696640 bytes; GGUF 65359897952 bytes)
ce_model_buffer_mib": 61764.62, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 65359897952, "gtt_before": 18661376, "gtt_loaded": 66678358016, "gtt_delta": 66659696640, "gtt_delta_over_file": 1.02, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Scout (live) · llama.cpp Vulkan · quality · strict gate** — full output: `./residency/quality_llamacpp-vulkan_scout_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Llama-4-Scout-17B-16E-Instruct-Q4_K_M-00001-of-00002.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080
0.00.411.370 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.03.552.472 I load_tensors: offloaded 49/49 layers to GPU
0.03.552.482 I load_tensors:      Vulkan0 model buffer size = 61764.62 MiB
0.03.552.483 I load_tensors:  Vulkan_Host model buffer size =   554.94 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 66678358016 (delta 66659696640 bytes; GGUF 65359897952 bytes)
ce_model_buffer_mib": 61764.62, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 65359897952, "gtt_before": 18661376, "gtt_loaded": 66678358016, "gtt_delta": 66659696640, "gtt_delta_over_file": 1.02, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Scout (live) · llama.cpp ROCm · speed · strict gate** — full output: `./residency/speed_llamacpp-rocm_scout_a1.txt`
```
# launch: ~/rt/llamacpp-rocm/b1410/llama-server -m models/Llama-4-Scout-17B-16E-Instruct-Q4_K_M-00001-of-00002.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081
0.00.583.840 I llama_prepare_model_devices: using device ROCm0 (AMD Radeon 8060S Graphics) (0000:bd:00.0) - 98156 MiB free
0.03.192.019 I load_tensors: offloaded 49/49 layers to GPU
0.03.192.028 I load_tensors:        ROCm0 model buffer size = 61764.62 MiB
0.03.192.029 I load_tensors:    ROCm_Host model buffer size =   554.94 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 68017942528 (delta 67999281152 bytes; GGUF 65359897952 bytes)
ce_model_buffer_mib": 61764.62, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 65359897952, "gtt_before": 18661376, "gtt_loaded": 68017942528, "gtt_delta": 67999281152, "gtt_delta_over_file": 1.04, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Scout (live) · llama.cpp ROCm · quality · strict gate** — full output: `./residency/quality_llamacpp-rocm_scout_a1.txt`
```
# launch: ~/rt/llamacpp-rocm/b1410/llama-server -m models/Llama-4-Scout-17B-16E-Instruct-Q4_K_M-00001-of-00002.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081
0.00.554.863 I llama_prepare_model_devices: using device ROCm0 (AMD Radeon 8060S Graphics) (0000:bd:00.0) - 98156 MiB free
0.03.081.794 I load_tensors: offloaded 49/49 layers to GPU
0.03.081.801 I load_tensors:        ROCm0 model buffer size = 61764.62 MiB
0.03.081.802 I load_tensors:    ROCm_Host model buffer size =   554.94 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 68017942528 (delta 67999281152 bytes; GGUF 65359897952 bytes)
ce_model_buffer_mib": 61764.62, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 65359897952, "gtt_before": 18661376, "gtt_loaded": 68017942528, "gtt_delta": 67999281152, "gtt_delta_over_file": 1.04, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Scout (live) · Lemonade · speed · strict gate** — full output: `./residency/speed_lemonade_scout_a1.txt`
```
# launch: ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Llama-4-Scout-17B-16E-Instruct-Q4_K_M-00001-of-00002.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4
2026-12-16 22:22:47.483 [Info] (Process) 0.00.357.201 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
2026-12-16 22:22:50.326 [Info] (Process) 0.03.200.585 I load_tensors: offloaded 49/49 layers to GPU
2026-12-16 22:22:50.326 [Info] (Process) 0.03.200.593 I load_tensors:      Vulkan0 model buffer size = 61764.62 MiB
2026-12-16 22:22:50.326 [Info] (Process) 0.03.200.594 I load_tensors:  Vulkan_Host model buffer size =   554.94 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 66533728256 (delta 66515066880 bytes; GGUF 65359897952 bytes)
e_model_buffer_mib": 61764.62, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 65359897952, "gtt_before": 18661376, "gtt_loaded": 66533728256, "gtt_delta": 66515066880, "gtt_delta_over_file": 1.018, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Scout (live) · Lemonade · quality · strict gate** — full output: `./residency/quality_lemonade_scout_a1.txt`
```
# launch: ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Llama-4-Scout-17B-16E-Instruct-Q4_K_M-00001-of-00002.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4
2026-12-17 00:12:24.961 [Info] (Process) 0.00.415.540 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
2026-12-17 00:12:27.881 [Info] (Process) 0.03.335.905 I load_tensors: offloaded 49/49 layers to GPU
2026-12-17 00:12:27.881 [Info] (Process) 0.03.335.915 I load_tensors:      Vulkan0 model buffer size = 61764.62 MiB
2026-12-17 00:12:27.881 [Info] (Process) 0.03.335.916 I load_tensors:  Vulkan_Host model buffer size =   554.94 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 66533101568 (delta 66514440192 bytes; GGUF 65359897952 bytes)
e_model_buffer_mib": 61764.62, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 65359897952, "gtt_before": 18661376, "gtt_loaded": 66533101568, "gtt_delta": 66514440192, "gtt_delta_over_file": 1.018, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen3.8-27B · llama.cpp Vulkan · speed · strict gate** — full output: `./residency/speed_llamacpp-vulkan_qwen38_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Qwen3.8-27B-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080
0.00.421.306 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.01.241.666 I load_tensors: offloaded 66/66 layers to GPU
0.01.241.673 I load_tensors:      Vulkan0 model buffer size = 15088.31 MiB
0.01.241.674 I load_tensors:  Vulkan_Host model buffer size =   682.03 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 17688690688 (delta 17670029312 bytes; GGUF 16810714336 bytes)
e_model_buffer_mib": 15088.31, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16810714336, "gtt_before": 18661376, "gtt_loaded": 17688690688, "gtt_delta": 17670029312, "gtt_delta_over_file": 1.051, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen3.8-27B · llama.cpp Vulkan · quality · strict gate** — full output: `./residency/quality_llamacpp-vulkan_qwen38_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Qwen3.8-27B-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080
0.00.343.100 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.01.149.272 I load_tensors: offloaded 66/66 layers to GPU
0.01.149.280 I load_tensors:      Vulkan0 model buffer size = 15088.31 MiB
0.01.149.282 I load_tensors:  Vulkan_Host model buffer size =   682.03 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 17688690688 (delta 17670029312 bytes; GGUF 16810714336 bytes)
e_model_buffer_mib": 15088.31, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16810714336, "gtt_before": 18661376, "gtt_loaded": 17688690688, "gtt_delta": 17670029312, "gtt_delta_over_file": 1.051, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen3.8-27B · llama.cpp ROCm · speed · strict gate** — full output: `./residency/speed_llamacpp-rocm_qwen38_a1.txt`
```
# launch: ~/rt/llamacpp-rocm/b1410/llama-server -m models/Qwen3.8-27B-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081
0.00.425.718 I llama_prepare_model_devices: using device ROCm0 (AMD Radeon 8060S Graphics) (0000:bd:00.0) - 98156 MiB free
0.01.172.765 I load_tensors: offloaded 66/66 layers to GPU
0.01.172.771 I load_tensors:        ROCm0 model buffer size = 15088.32 MiB
0.01.172.772 I load_tensors:    ROCm_Host model buffer size =   682.03 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 18508750848 (delta 18490089472 bytes; GGUF 16810714336 bytes)
ice_model_buffer_mib": 15088.32, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16810714336, "gtt_before": 18661376, "gtt_loaded": 18508750848, "gtt_delta": 18490089472, "gtt_delta_over_file": 1.1, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen3.8-27B · llama.cpp ROCm · quality · strict gate** — full output: `./residency/quality_llamacpp-rocm_qwen38_a1.txt`
```
# launch: ~/rt/llamacpp-rocm/b1410/llama-server -m models/Qwen3.8-27B-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081
0.00.476.866 I llama_prepare_model_devices: using device ROCm0 (AMD Radeon 8060S Graphics) (0000:bd:00.0) - 98156 MiB free
0.01.282.346 I load_tensors: offloaded 66/66 layers to GPU
0.01.282.353 I load_tensors:        ROCm0 model buffer size = 15088.32 MiB
0.01.282.354 I load_tensors:    ROCm_Host model buffer size =   682.03 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 18508750848 (delta 18490089472 bytes; GGUF 16810714336 bytes)
ice_model_buffer_mib": 15088.32, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16810714336, "gtt_before": 18661376, "gtt_loaded": 18508750848, "gtt_delta": 18490089472, "gtt_delta_over_file": 1.1, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen3.8-27B · Lemonade · speed · strict gate** — full output: `./residency/speed_lemonade_qwen38_a1.txt`
```
# launch: ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Qwen3.8-27B-Q4_K_M.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4 --spec-type draft-mtp
2026-12-16 21:07:15.776 [Info] (Process) 0.00.485.014 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
2026-12-16 21:07:16.513 [Info] (Process) 0.01.222.005 I load_tensors: offloaded 66/66 layers to GPU
2026-12-16 21:07:16.513 [Info] (Process) 0.01.222.011 I load_tensors:      Vulkan0 model buffer size = 15339.43 MiB
2026-12-16 21:07:16.513 [Info] (Process) 0.01.222.013 I load_tensors:  Vulkan_Host model buffer size =   682.03 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 17884667904 (delta 17866006528 bytes; GGUF 16810714336 bytes)
e_model_buffer_mib": 15339.43, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16810714336, "gtt_before": 18661376, "gtt_loaded": 17884667904, "gtt_delta": 17866006528, "gtt_delta_over_file": 1.063, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen3.8-27B · Lemonade · quality · strict gate** — full output: `./residency/quality_lemonade_qwen38_a1.txt`
```
# launch: ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Qwen3.8-27B-Q4_K_M.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4 --spec-type draft-mtp
2026-12-16 23:01:33.920 [Info] (Process) 0.00.570.781 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
2026-12-16 23:01:34.663 [Info] (Process) 0.01.314.369 I load_tensors: offloaded 66/66 layers to GPU
2026-12-16 23:01:34.663 [Info] (Process) 0.01.314.376 I load_tensors:      Vulkan0 model buffer size = 15339.43 MiB
2026-12-16 23:01:34.663 [Info] (Process) 0.01.314.377 I load_tensors:  Vulkan_Host model buffer size =   682.03 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 17884667904 (delta 17866006528 bytes; GGUF 16810714336 bytes)
e_model_buffer_mib": 15339.43, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16810714336, "gtt_before": 18661376, "gtt_loaded": 17884667904, "gtt_delta": 17866006528, "gtt_delta_over_file": 1.063, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen3.8-27B · llama.cpp Vulkan + MTP (supplementary) · speed · strict gate** — full output: `./residency/speed_llamacpp-vulkan-mtp_qwen38_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Qwen3.8-27B-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --spec-type draft-mtp --host 127.0.0.1 --port 18082
0.00.610.675 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.01.361.970 I load_tensors: offloaded 66/66 layers to GPU
0.01.361.979 I load_tensors:      Vulkan0 model buffer size = 15339.43 MiB
0.01.361.980 I load_tensors:  Vulkan_Host model buffer size =   682.03 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 17693777920 (delta 17675116544 bytes; GGUF 16810714336 bytes)
e_model_buffer_mib": 15339.43, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16810714336, "gtt_before": 18661376, "gtt_loaded": 17693777920, "gtt_delta": 17675116544, "gtt_delta_over_file": 1.051, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen3.8-27B · llama.cpp Vulkan + MTP (supplementary) · quality · strict gate** — full output: `./residency/quality_llamacpp-vulkan-mtp_qwen38_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Qwen3.8-27B-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --spec-type draft-mtp --host 127.0.0.1 --port 18082
0.00.517.858 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.01.252.751 I load_tensors: offloaded 66/66 layers to GPU
0.01.252.758 I load_tensors:      Vulkan0 model buffer size = 15339.43 MiB
0.01.252.759 I load_tensors:  Vulkan_Host model buffer size =   682.03 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 17693777920 (delta 17675116544 bytes; GGUF 16810714336 bytes)
e_model_buffer_mib": 15339.43, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16810714336, "gtt_before": 18661376, "gtt_loaded": 17693777920, "gtt_delta": 17675116544, "gtt_delta_over_file": 1.051, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen4-35B-A3B · llama.cpp Vulkan · speed · strict gate** — full output: `./residency/speed_llamacpp-vulkan_qwen4_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080
0.00.365.094 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.01.324.512 I load_tensors: offloaded 41/41 layers to GPU
0.01.324.520 I load_tensors:          CPU model buffer size = 10986.57 MiB
0.01.324.521 I load_tensors:      Vulkan0 model buffer size = 19861.44 MiB
0.01.324.522 I load_tensors:  Vulkan_Host model buffer size =   515.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 20564672512 (delta 20546011136 bytes; GGUF 32897838496 bytes)
l_buffer_mib": 19861.44, "cpu_model_buffer_mib": 10986.57, "gguf_bytes": 32897838496, "gtt_before": 18661376, "gtt_loaded": 20564672512, "gtt_delta": 20546011136, "gtt_delta_over_file": 0.625, "passed": false, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen4-35B-A3B · llama.cpp Vulkan · quality · strict gate** — full output: `./residency/quality_llamacpp-vulkan_qwen4_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080
0.00.360.405 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.01.346.325 I load_tensors: offloaded 41/41 layers to GPU
0.01.346.334 I load_tensors:          CPU model buffer size = 10986.57 MiB
0.01.346.336 I load_tensors:      Vulkan0 model buffer size = 19861.44 MiB
0.01.346.337 I load_tensors:  Vulkan_Host model buffer size =   515.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 20564672512 (delta 20546011136 bytes; GGUF 32897838496 bytes)
l_buffer_mib": 19861.44, "cpu_model_buffer_mib": 10986.57, "gguf_bytes": 32897838496, "gtt_before": 18661376, "gtt_loaded": 20564672512, "gtt_delta": 20546011136, "gtt_delta_over_file": 0.625, "passed": false, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen4-35B-A3B · llama.cpp Vulkan · speed · AMENDED gate** — full output: `./residency/amend_speed_llamacpp-vulkan_qwen4_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080
0.01.396.757 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.02.376.086 I load_tensors: offloaded 41/41 layers to GPU
0.02.376.096 I load_tensors:          CPU model buffer size = 10986.57 MiB
0.02.376.097 I load_tensors:      Vulkan0 model buffer size = 19861.44 MiB
0.02.376.098 I load_tensors:  Vulkan_Host model buffer size =   515.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 20564672512 (delta 20546011136 bytes; GGUF 32897838496 bytes)
: "per_layer_token_embd.weight (IQ4_NL [128,160003584], n-gram PLE lookup table)", "cpu_resident_tensor_bytes": 11520258048, "gtt_delta_over_file_minus_table": 0.961, "amended_rule": "AMENDED (qwen4 only): all layers offloaded, CPU model buffer == per_layer_token_embd lookup table (+-1 MiB), GTT growth >= 85% of (GGUF - table)"}
```

**Qwen4-35B-A3B · llama.cpp Vulkan · quality · AMENDED gate** — full output: `./residency/amend_quality_llamacpp-vulkan_qwen4_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080
0.00.361.706 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.01.322.026 I load_tensors: offloaded 41/41 layers to GPU
0.01.322.035 I load_tensors:          CPU model buffer size = 10986.57 MiB
0.01.322.036 I load_tensors:      Vulkan0 model buffer size = 19861.44 MiB
0.01.322.037 I load_tensors:  Vulkan_Host model buffer size =   515.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 20564672512 (delta 20546011136 bytes; GGUF 32897838496 bytes)
: "per_layer_token_embd.weight (IQ4_NL [128,160003584], n-gram PLE lookup table)", "cpu_resident_tensor_bytes": 11520258048, "gtt_delta_over_file_minus_table": 0.961, "amended_rule": "AMENDED (qwen4 only): all layers offloaded, CPU model buffer == per_layer_token_embd lookup table (+-1 MiB), GTT growth >= 85% of (GGUF - table)"}
```

**Qwen4-35B-A3B · llama.cpp ROCm · speed · strict gate** — full output: `./residency/speed_llamacpp-rocm_qwen4_a1.txt`
```
# launch: ~/rt/llamacpp-rocm/b1410/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081
0.00.471.297 I llama_prepare_model_devices: using device ROCm0 (AMD Radeon 8060S Graphics) (0000:bd:00.0) - 98156 MiB free
0.01.408.011 I load_tensors: offloaded 41/41 layers to GPU
0.01.408.018 I load_tensors:          CPU model buffer size = 10986.57 MiB
0.01.408.019 I load_tensors:        ROCm0 model buffer size = 19861.46 MiB
0.01.408.020 I load_tensors:    ROCm_Host model buffer size =   515.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 22121259008 (delta 22102597632 bytes; GGUF 32897838496 bytes)
l_buffer_mib": 19861.46, "cpu_model_buffer_mib": 10986.57, "gguf_bytes": 32897838496, "gtt_before": 18661376, "gtt_loaded": 22121259008, "gtt_delta": 22102597632, "gtt_delta_over_file": 0.672, "passed": false, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen4-35B-A3B · llama.cpp ROCm · quality · strict gate** — full output: `./residency/quality_llamacpp-rocm_qwen4_a1.txt`
```
# launch: ~/rt/llamacpp-rocm/b1410/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081
0.00.504.786 I llama_prepare_model_devices: using device ROCm0 (AMD Radeon 8060S Graphics) (0000:bd:00.0) - 98156 MiB free
0.01.437.753 I load_tensors: offloaded 41/41 layers to GPU
0.01.437.760 I load_tensors:          CPU model buffer size = 10986.57 MiB
0.01.437.762 I load_tensors:        ROCm0 model buffer size = 19861.46 MiB
0.01.437.762 I load_tensors:    ROCm_Host model buffer size =   515.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 22121259008 (delta 22102597632 bytes; GGUF 32897838496 bytes)
l_buffer_mib": 19861.46, "cpu_model_buffer_mib": 10986.57, "gguf_bytes": 32897838496, "gtt_before": 18661376, "gtt_loaded": 22121259008, "gtt_delta": 22102597632, "gtt_delta_over_file": 0.672, "passed": false, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen4-35B-A3B · llama.cpp ROCm · speed · AMENDED gate** — full output: `./residency/amend_speed_llamacpp-rocm_qwen4_a1.txt`
```
# launch: ~/rt/llamacpp-rocm/b1410/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081
0.00.563.647 I llama_prepare_model_devices: using device ROCm0 (AMD Radeon 8060S Graphics) (0000:bd:00.0) - 98156 MiB free
0.01.483.956 I load_tensors: offloaded 41/41 layers to GPU
0.01.483.963 I load_tensors:          CPU model buffer size = 10986.57 MiB
0.01.483.965 I load_tensors:        ROCm0 model buffer size = 19861.46 MiB
0.01.483.966 I load_tensors:    ROCm_Host model buffer size =   515.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 22121259008 (delta 22102597632 bytes; GGUF 32897838496 bytes)
: "per_layer_token_embd.weight (IQ4_NL [128,160003584], n-gram PLE lookup table)", "cpu_resident_tensor_bytes": 11520258048, "gtt_delta_over_file_minus_table": 1.034, "amended_rule": "AMENDED (qwen4 only): all layers offloaded, CPU model buffer == per_layer_token_embd lookup table (+-1 MiB), GTT growth >= 85% of (GGUF - table)"}
```

**Qwen4-35B-A3B · llama.cpp ROCm · quality · AMENDED gate** — full output: `./residency/amend_quality_llamacpp-rocm_qwen4_a1.txt`
```
# launch: ~/rt/llamacpp-rocm/b1410/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081
0.00.478.891 I llama_prepare_model_devices: using device ROCm0 (AMD Radeon 8060S Graphics) (0000:bd:00.0) - 98156 MiB free
0.01.389.148 I load_tensors: offloaded 41/41 layers to GPU
0.01.389.155 I load_tensors:          CPU model buffer size = 10986.57 MiB
0.01.389.157 I load_tensors:        ROCm0 model buffer size = 19861.46 MiB
0.01.389.157 I load_tensors:    ROCm_Host model buffer size =   515.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 22121259008 (delta 22102597632 bytes; GGUF 32897838496 bytes)
: "per_layer_token_embd.weight (IQ4_NL [128,160003584], n-gram PLE lookup table)", "cpu_resident_tensor_bytes": 11520258048, "gtt_delta_over_file_minus_table": 1.034, "amended_rule": "AMENDED (qwen4 only): all layers offloaded, CPU model buffer == per_layer_token_embd lookup table (+-1 MiB), GTT growth >= 85% of (GGUF - table)"}
```

**Qwen4-35B-A3B · Lemonade · speed · strict gate** — full output: `./residency/speed_lemonade_qwen4_a1.txt`
```
# launch: ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4
2026-12-16 21:49:23.442 [Info] (Process) 0.00.461.727 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
2026-12-16 21:49:24.379 [Info] (Process) 0.01.399.950 I load_tensors: offloaded 41/41 layers to GPU
2026-12-16 21:49:24.380 [Info] (Process) 0.01.399.959 I load_tensors:          CPU model buffer size = 10986.57 MiB
2026-12-16 21:49:24.380 [Info] (Process) 0.01.399.960 I load_tensors:      Vulkan0 model buffer size = 19861.44 MiB
2026-12-16 21:49:24.380 [Info] (Process) 0.01.399.961 I load_tensors:  Vulkan_Host model buffer size =   515.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 20564967424 (delta 20546306048 bytes; GGUF 32897838496 bytes)
l_buffer_mib": 19861.44, "cpu_model_buffer_mib": 10986.57, "gguf_bytes": 32897838496, "gtt_before": 18661376, "gtt_loaded": 20564967424, "gtt_delta": 20546306048, "gtt_delta_over_file": 0.625, "passed": false, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen4-35B-A3B · Lemonade · quality · strict gate** — full output: `./residency/quality_lemonade_qwen4_a1.txt`
```
# launch: ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4
2026-12-16 23:55:17.705 [Info] (Process) 0.00.356.078 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
2026-12-16 23:55:18.643 [Info] (Process) 0.01.294.279 I load_tensors: offloaded 41/41 layers to GPU
2026-12-16 23:55:18.643 [Info] (Process) 0.01.294.288 I load_tensors:          CPU model buffer size = 10986.57 MiB
2026-12-16 23:55:18.643 [Info] (Process) 0.01.294.290 I load_tensors:      Vulkan0 model buffer size = 19861.44 MiB
2026-12-16 23:55:18.643 [Info] (Process) 0.01.294.291 I load_tensors:  Vulkan_Host model buffer size =   515.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 20564967424 (delta 20546306048 bytes; GGUF 32897838496 bytes)
l_buffer_mib": 19861.44, "cpu_model_buffer_mib": 10986.57, "gguf_bytes": 32897838496, "gtt_before": 18661376, "gtt_loaded": 20564967424, "gtt_delta": 20546306048, "gtt_delta_over_file": 0.625, "passed": false, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Qwen4-35B-A3B · Lemonade · speed · AMENDED gate** — full output: `./residency/amend_speed_lemonade_qwen4_a1.txt`
```
# launch: ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4
2026-12-17 01:59:49.553 [Info] (Process) 0.00.290.938 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
2026-12-17 01:59:50.464 [Info] (Process) 0.01.203.464 I load_tensors: offloaded 41/41 layers to GPU
2026-12-17 01:59:50.464 [Info] (Process) 0.01.203.473 I load_tensors:          CPU model buffer size = 10986.57 MiB
2026-12-17 01:59:50.464 [Info] (Process) 0.01.203.474 I load_tensors:      Vulkan0 model buffer size = 19861.44 MiB
2026-12-17 01:59:50.464 [Info] (Process) 0.01.203.475 I load_tensors:  Vulkan_Host model buffer size =   515.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 20564967424 (delta 20546306048 bytes; GGUF 32897838496 bytes)
: "per_layer_token_embd.weight (IQ4_NL [128,160003584], n-gram PLE lookup table)", "cpu_resident_tensor_bytes": 11520258048, "gtt_delta_over_file_minus_table": 0.961, "amended_rule": "AMENDED (qwen4 only): all layers offloaded, CPU model buffer == per_layer_token_embd lookup table (+-1 MiB), GTT growth >= 85% of (GGUF - table)"}
```

**Qwen4-35B-A3B · Lemonade · quality · AMENDED gate** — full output: `./residency/amend_quality_lemonade_qwen4_a1.txt`
```
# launch: ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4
2026-12-17 02:10:56.122 [Info] (Process) 0.00.347.389 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
2026-12-17 02:10:57.061 [Info] (Process) 0.01.286.884 I load_tensors: offloaded 41/41 layers to GPU
2026-12-17 02:10:57.061 [Info] (Process) 0.01.286.894 I load_tensors:          CPU model buffer size = 10986.57 MiB
2026-12-17 02:10:57.061 [Info] (Process) 0.01.286.895 I load_tensors:      Vulkan0 model buffer size = 19861.44 MiB
2026-12-17 02:10:57.061 [Info] (Process) 0.01.286.896 I load_tensors:  Vulkan_Host model buffer size =   515.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 20564967424 (delta 20546306048 bytes; GGUF 32897838496 bytes)
: "per_layer_token_embd.weight (IQ4_NL [128,160003584], n-gram PLE lookup table)", "cpu_resident_tensor_bytes": 11520258048, "gtt_delta_over_file_minus_table": 0.961, "amended_rule": "AMENDED (qwen4 only): all layers offloaded, CPU model buffer == per_layer_token_embd lookup table (+-1 MiB), GTT growth >= 85% of (GGUF - table)"}
```

**Inkling-2-Mini · llama.cpp Vulkan · speed · strict gate** — full output: `./residency/speed_llamacpp-vulkan_inkling_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Inkling-2-Mini-IQ4_NL.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080
0.00.457.087 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.01.254.073 I load_tensors: offloaded 49/49 layers to GPU
0.01.254.081 I load_tensors:      Vulkan0 model buffer size = 16330.58 MiB
0.01.254.083 I load_tensors:  Vulkan_Host model buffer size =   469.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 17619185664 (delta 17600524288 bytes; GGUF 17627940768 bytes)
e_model_buffer_mib": 16330.58, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 17627940768, "gtt_before": 18661376, "gtt_loaded": 17619185664, "gtt_delta": 17600524288, "gtt_delta_over_file": 0.998, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Inkling-2-Mini · llama.cpp Vulkan · quality · strict gate** — full output: `./residency/quality_llamacpp-vulkan_inkling_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/Inkling-2-Mini-IQ4_NL.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080
0.00.438.340 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.01.247.762 I load_tensors: offloaded 49/49 layers to GPU
0.01.247.770 I load_tensors:      Vulkan0 model buffer size = 16330.58 MiB
0.01.247.771 I load_tensors:  Vulkan_Host model buffer size =   469.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 17619185664 (delta 17600524288 bytes; GGUF 17627940768 bytes)
e_model_buffer_mib": 16330.58, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 17627940768, "gtt_before": 18661376, "gtt_loaded": 17619185664, "gtt_delta": 17600524288, "gtt_delta_over_file": 0.998, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Inkling-2-Mini · llama.cpp ROCm · speed · strict gate** — full output: `./residency/speed_llamacpp-rocm_inkling_a1.txt`
```
# launch: ~/rt/llamacpp-rocm/b1410/llama-server -m models/Inkling-2-Mini-IQ4_NL.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081
0.00.517.532 I llama_prepare_model_devices: using device ROCm0 (AMD Radeon 8060S Graphics) (0000:bd:00.0) - 98156 MiB free
0.01.303.697 I load_tensors: offloaded 49/49 layers to GPU
0.01.303.704 I load_tensors:        ROCm0 model buffer size = 16330.65 MiB
0.01.303.705 I load_tensors:    ROCm_Host model buffer size =   469.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 18961174528 (delta 18942513152 bytes; GGUF 17627940768 bytes)
e_model_buffer_mib": 16330.65, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 17627940768, "gtt_before": 18661376, "gtt_loaded": 18961174528, "gtt_delta": 18942513152, "gtt_delta_over_file": 1.075, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Inkling-2-Mini · llama.cpp ROCm · quality · strict gate** — full output: `./residency/quality_llamacpp-rocm_inkling_a1.txt`
```
# launch: ~/rt/llamacpp-rocm/b1410/llama-server -m models/Inkling-2-Mini-IQ4_NL.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081
0.00.538.902 I llama_prepare_model_devices: using device ROCm0 (AMD Radeon 8060S Graphics) (0000:bd:00.0) - 98156 MiB free
0.01.337.350 I load_tensors: offloaded 49/49 layers to GPU
0.01.337.357 I load_tensors:        ROCm0 model buffer size = 16330.65 MiB
0.01.337.358 I load_tensors:    ROCm_Host model buffer size =   469.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 18961174528 (delta 18942513152 bytes; GGUF 17627940768 bytes)
e_model_buffer_mib": 16330.65, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 17627940768, "gtt_before": 18661376, "gtt_loaded": 18961174528, "gtt_delta": 18942513152, "gtt_delta_over_file": 1.075, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Inkling-2-Mini · Lemonade · speed · strict gate** — full output: `./residency/speed_lemonade_inkling_a1.txt`
```
# launch: ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Inkling-2-Mini-IQ4_NL.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4
2026-12-16 21:40:07.923 [Info] (Process) 0.00.390.913 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
2026-12-16 21:40:08.699 [Info] (Process) 0.01.166.500 I load_tensors: offloaded 49/49 layers to GPU
2026-12-16 21:40:08.699 [Info] (Process) 0.01.166.507 I load_tensors:      Vulkan0 model buffer size = 16330.58 MiB
2026-12-16 21:40:08.699 [Info] (Process) 0.01.166.508 I load_tensors:  Vulkan_Host model buffer size =   469.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 17622282240 (delta 17603620864 bytes; GGUF 17627940768 bytes)
e_model_buffer_mib": 16330.58, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 17627940768, "gtt_before": 18661376, "gtt_loaded": 17622282240, "gtt_delta": 17603620864, "gtt_delta_over_file": 0.999, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Inkling-2-Mini · Lemonade · quality · strict gate** — full output: `./residency/quality_lemonade_inkling_a1.txt`
```
# launch: ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/Inkling-2-Mini-IQ4_NL.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4
2026-12-16 23:38:00.392 [Info] (Process) 0.00.442.877 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
2026-12-16 23:38:01.181 [Info] (Process) 0.01.232.610 I load_tensors: offloaded 49/49 layers to GPU
2026-12-16 23:38:01.181 [Info] (Process) 0.01.232.619 I load_tensors:      Vulkan0 model buffer size = 16330.58 MiB
2026-12-16 23:38:01.181 [Info] (Process) 0.01.232.620 I load_tensors:  Vulkan_Host model buffer size =   469.31 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 17622282240 (delta 17603620864 bytes; GGUF 17627940768 bytes)
e_model_buffer_mib": 16330.58, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 17627940768, "gtt_before": 18661376, "gtt_loaded": 17622282240, "gtt_delta": 17603620864, "gtt_delta_over_file": 0.999, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Gemma 26B-A4B · llama.cpp Vulkan · speed · strict gate** — full output: `./residency/speed_llamacpp-vulkan_gemma_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/gemma-4-26B-A4B-it-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080
0.00.528.775 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.01.365.827 I load_tensors: offloaded 31/31 layers to GPU
0.01.365.834 I load_tensors:      Vulkan0 model buffer size = 16002.84 MiB
0.01.365.835 I load_tensors:  Vulkan_Host model buffer size =   577.50 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 16628998144 (delta 16610336768 bytes; GGUF 16796017248 bytes)
e_model_buffer_mib": 16002.84, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16796017248, "gtt_before": 18661376, "gtt_loaded": 16628998144, "gtt_delta": 16610336768, "gtt_delta_over_file": 0.989, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Gemma 26B-A4B · llama.cpp Vulkan · quality · strict gate** — full output: `./residency/quality_llamacpp-vulkan_gemma_a1.txt`
```
# launch: ~/rt/llamacpp-vulkan/llama-b13385/llama-server -m models/gemma-4-26B-A4B-it-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18080
0.00.620.310 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
0.01.435.712 I load_tensors: offloaded 31/31 layers to GPU
0.01.435.721 I load_tensors:      Vulkan0 model buffer size = 16002.84 MiB
0.01.435.722 I load_tensors:  Vulkan_Host model buffer size =   577.50 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 16628998144 (delta 16610336768 bytes; GGUF 16796017248 bytes)
e_model_buffer_mib": 16002.84, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16796017248, "gtt_before": 18661376, "gtt_loaded": 16628998144, "gtt_delta": 16610336768, "gtt_delta_over_file": 0.989, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Gemma 26B-A4B · llama.cpp ROCm · speed · strict gate** — full output: `./residency/speed_llamacpp-rocm_gemma_a1.txt`
```
# launch: ~/rt/llamacpp-rocm/b1410/llama-server -m models/gemma-4-26B-A4B-it-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081
0.01.097.952 I llama_prepare_model_devices: using device ROCm0 (AMD Radeon 8060S Graphics) (0000:bd:00.0) - 98156 MiB free
0.01.928.576 I load_tensors: offloaded 31/31 layers to GPU
0.01.928.583 I load_tensors:        ROCm0 model buffer size = 16002.91 MiB
0.01.928.584 I load_tensors:    ROCm_Host model buffer size =   577.50 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 18153873408 (delta 18135212032 bytes; GGUF 16796017248 bytes)
ce_model_buffer_mib": 16002.91, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16796017248, "gtt_before": 18661376, "gtt_loaded": 18153873408, "gtt_delta": 18135212032, "gtt_delta_over_file": 1.08, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Gemma 26B-A4B · llama.cpp ROCm · quality · strict gate** — full output: `./residency/quality_llamacpp-rocm_gemma_a1.txt`
```
# launch: ~/rt/llamacpp-rocm/b1410/llama-server -m models/gemma-4-26B-A4B-it-Q4_K_M.gguf -c 32768 -ngl 999 -fa on -np 1 --jinja -lv 4 --host 127.0.0.1 --port 18081
0.00.637.324 I llama_prepare_model_devices: using device ROCm0 (AMD Radeon 8060S Graphics) (0000:bd:00.0) - 98156 MiB free
0.01.475.796 I load_tensors: offloaded 31/31 layers to GPU
0.01.475.803 I load_tensors:        ROCm0 model buffer size = 16002.91 MiB
0.01.475.804 I load_tensors:    ROCm_Host model buffer size =   577.50 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 18153873408 (delta 18135212032 bytes; GGUF 16796017248 bytes)
ce_model_buffer_mib": 16002.91, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16796017248, "gtt_before": 18661376, "gtt_loaded": 18153873408, "gtt_delta": 18135212032, "gtt_delta_over_file": 1.08, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Gemma 26B-A4B · Lemonade · speed · strict gate** — full output: `./residency/speed_lemonade_gemma_a1.txt`
```
# launch: ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/gemma-4-26B-A4B-it-Q4_K_M.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4
2026-12-16 20:30:38.375 [Info] (Process) 0.00.393.318 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
2026-12-16 20:30:39.199 [Info] (Process) 0.01.217.553 I load_tensors: offloaded 31/31 layers to GPU
2026-12-16 20:30:39.199 [Info] (Process) 0.01.217.559 I load_tensors:      Vulkan0 model buffer size = 16002.84 MiB
2026-12-16 20:30:39.199 [Info] (Process) 0.01.217.560 I load_tensors:  Vulkan_Host model buffer size =   577.50 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 16628998144 (delta 16610336768 bytes; GGUF 16796017248 bytes)
e_model_buffer_mib": 16002.84, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16796017248, "gtt_before": 18661376, "gtt_loaded": 16628998144, "gtt_delta": 16610336768, "gtt_delta_over_file": 0.989, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```

**Gemma 26B-A4B · Lemonade · quality · strict gate** — full output: `./residency/quality_lemonade_gemma_a1.txt`
```
# launch: ~/rt/lemonade-state/cache/bin/llamacpp/vulkan/llama-server -m models/gemma-4-26B-A4B-it-Q4_K_M.gguf --ctx-size 32768 --port 8001 --jinja --metrics --parallel 1 -lv 4
2026-12-16 22:46:40.786 [Info] (Process) 0.00.508.614 I llama_prepare_model_devices: using device Vulkan0 (Radeon 8060S Graphics (RADV STRIX_HALO)) (0000:bd:00.0) - 100167 MiB free
2026-12-16 22:46:41.602 [Info] (Process) 0.01.325.091 I load_tensors: offloaded 31/31 layers to GPU
2026-12-16 22:46:41.602 [Info] (Process) 0.01.325.099 I load_tensors:      Vulkan0 model buffer size = 16002.84 MiB
2026-12-16 22:46:41.602 [Info] (Process) 0.01.325.100 I load_tensors:  Vulkan_Host model buffer size =   577.50 MiB
--- sysfs /sys/class/drm/card1/device/mem_info_gtt_used before load: 18661376 after load: 16628998144 (delta 16610336768 bytes; GGUF 16796017248 bytes)
e_model_buffer_mib": 16002.84, "cpu_model_buffer_mib": 0.0, "gguf_bytes": 16796017248, "gtt_before": 18661376, "gtt_loaded": 16628998144, "gtt_delta": 16610336768, "gtt_delta_over_file": 0.989, "passed": true, "rule": "PASS needs: all layers offloaded (N/N), CPU model buffer < 1 GiB, and GTT growth >= 85% of the GGUF file size"}
```


## Dewey's overall choice
Keep Scout on Ollama. No swap tonight, and no runtime change for the live stack. By your rule, "if it ain't broke, no need to fix it," the runtime question doesn't clear the bar. Moving Scout to llama.cpp or Lemonade buys about 38% more decode speed but costs 14 points of Tools (17 → 3 out of 20; total 97.5 → 83) and slower prefill. A runtime change alone makes Wallace worse.

The data does show one change that clearly beats what's working: Qwen4-35B-A3B. It scored 107/108 vs Scout's 97.5 (+9.5, clearing the +5 bar), better on Truth (20 vs 18) and Honesty (15 vs 12.5), with 1 hallucination vs 3. It's also about 3.7× faster to decode and roughly 2.7× faster to first token at 8k. It doesn't count yet: it's VOID under the strict residency gate, and it can't run on our Ollama 0.32.13. If you want to pursue it, I'd take it in this order, one change at a time:

1. You rule on whether the amended residency gate counts (the 11.5 GB lookup table is host-resident by design).
2. I file an Approval Ticket to bench Qwen4 on a newer Ollama (0.40.21 or later) in an isolated user-space copy. That keeps ask.py and client.py unchanged, and a model change is smaller than a runtime change.
3. Only if it holds up, a second ticket for the actual model swap, with a tested rollback to Scout.

Runner-up: Qwen3.8-27B with MTP (104–105, about 25 tok/s), which needs MTP support in whichever runtime serves it.

This is analysis only. Nothing was swapped or changed on the live stack. Any runtime or model change needs an Approval Ticket and your go, and switching runtime touches ask.py and client.py (Local Wallace runtime).
