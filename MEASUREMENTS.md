# QVAC SDK measurements on home hardware

Lab log, 9–11 October 2026, `@qvac/sdk` 0.21.0 and `@qvac/cli`, Node 22. Each figure comes from a few runs of the same three prompts (a technical explanation, a shopping list, a one-line translation into Italian). Values are taken after the first prompt unless stated, because the first prompt on GPU always includes a warm-up. Raw output for each run is in the per-machine folders.

## 1. NUC01: Pentium Silver J5040, 4 cores, no AVX, 8 GB RAM, Intel UHD 605

Model: Llama 3.2 1B Instruct Q4_0 (773 MB).

| Backend | Load | Extra RAM after load | TTFT | Prefill | Generation |
| --- | --- | --- | --- | --- | --- |
| GPU (Vulkan, UHD 605) | 10.6 s | +1.55 GB | 14.4–14.7 s | 3.6–3.9 tok/s | 3.7–4.2 tok/s |
| CPU | 6.9 s | +0.36 GB | 3.1–3.3 s | 16.7–17.5 tok/s | 7.8–9.1 tok/s |

- First start (download from the QVAC registry plus load): 83 s.
- On this device the CPU beats the GPU on everything: TTFT 4.7× lower, generation 2.3× faster, a quarter of the RAM. The CPU path works without AVX.
- Prefill is as slow as generation on the GPU: 15 s before the first word is not usable for a voice assistant.
- At ~4–8 tok/s, response length is the main latency lever: 300 tokens take 40–100 s.
- `cacheTokens` was 0 on every request: a fixed system prompt is processed again each time.
- Quality: the 1B model got the translation wrong (wrong weekday, "3 pm" mistranslated) on every run, and answers changed from run to run. Evaluation needs several runs per prompt at a fixed temperature.

## 2. Legion: Ryzen 9 7945HX, 16 cores / 32 threads, 32 GB RAM, NVIDIA discrete GPU (Windows)

Llama 3.2 1B Q4_0:

| Backend | Load | Extra RAM | TTFT | Prefill | Generation |
| --- | --- | --- | --- | --- | --- |
| GPU | 39.7 s (incl. download) | +0.86 GB | 1.73 s on the first prompt, then ~30 ms | ~1,800 tok/s | 161–162 tok/s |
| CPU | 3.6 s | +1.50 GB | 78–130 ms | 399–730 tok/s | 57–59 tok/s |

Larger models:

- **Qwen3 4B Q4_K_M:** the registry download failed with "Invalid device file, was modified" on the local store. The same file from Hugging Face via `fallbackSrc` worked. On GPU: TTFT ~55 ms, ~79 tok/s, +3.0 GB RAM. The translation became correct.
- **Qwen3.6 27B (17.6 GB, already cached by the desktop app):** loaded in 45.5 s, RAM went from 22.6 to 28.6 GB, and the laptop became unresponsive before the first token. The process had to be killed. Nothing checked available memory before loading.
- With `/no_think`, Qwen3 still emits empty `<think></think>` tags that the client has to strip.

## 3. omen01: i7-10700K, 8 cores / 16 threads, 32 GB RAM, GeForce GT 1030 (2 GB), Ubuntu Server 24.04

| Model | Backend | Load | TTFT | Generation | Extra RAM |
| --- | --- | --- | --- | --- | --- |
| Llama 3.2 1B | CPU | 3.6 s | 150–220 ms | ~47 tok/s | +1.0 GB |
| Llama 3.2 1B | GPU GT 1030 | 14.9 s | ~130 ms | ~44 tok/s | +0.9 GB |
| Qwen3 4B | CPU | 8.5 s | 320–380 ms | ~14.8 tok/s | +2.4 GB |
| Qwen3 4B | GPU GT 1030 | 36.6 s | 1.2–1.4 s | ~13.3 tok/s | +1.2 GB (rest in VRAM) |

The GT 1030 does not help: it ties with the CPU on the 1B and is slower on everything with the 4B, which does not fit in 2 GB.

### Larger models on CPU

| Model | Size | Predicted | Measured | TTFT |
| --- | --- | --- | --- | --- |
| Qwen3 4B Q4_K_M | 2.5 GB | ~15 tok/s | 14.8 tok/s | ~0.35 s |
| Qwen3 8B Q4_K_M | ~5 GB | ~7 tok/s | 8.1 tok/s | ~0.6 s |
| Qwen3.6 35B-A3B Q4_K_M (MoE) | ~21 GB, ~3B active | 10–15 tok/s | 10.9–11.8 tok/s | ~0.8 s |

- The rule holds: generation speed ≈ memory bandwidth (~37 GB/s here) ÷ GB of weights active per token. The MoE model is faster than the dense 8B while being four times larger.
- `os.freemem` underestimates RAM for large models, because memory-mapped weights land in the OS page cache.
- With `/no_think` in the prompt, the 35B-A3B still reasoned for 500–990 tokens per answer, ~80 s for a one-line translation. With `reasoning_budget: 0` in `modelConfig`: 42 / 108 / 16 tokens, 10.3–11.4 tok/s, the translation in 2.2 s and correct. Reasoning control changes response time by 40×, and model families handle it differently, so the app should decide it rather than the prompt.

## 4. chiaminer01: HP EliteDesk 800 G4, i5-8500, 6 cores, 16 GB RAM, Intel UHD 630, spinning system disk

| Model | Backend | TTFT | Generation |
| --- | --- | --- | --- |
| Llama 3.2 1B | CPU | ~250 ms | ~23.7 tok/s |
| Llama 3.2 1B | GPU UHD 630 | ~1.1 s | ~14.2 tok/s |
| Qwen3 4B | CPU | ~0.55 s | ~7.2 tok/s |
| Qwen3 4B | GPU UHD 630 | ~4.2 s | ~4.2 tok/s |

- Again the CPU wins on integrated graphics: 1.7× on generation, 4–8× on TTFT.
- After unloading the 4B on the integrated GPU, used RAM stayed at 4.17 GB (1.34 GB after the CPU run). Single observation.
- ~7 tok/s for the 4B is at the edge of comfortable reading: a mid-range PC should default to a 1–2B model.

## 5. Summary across machines

| Machine | 1B: TTFT / generation | 4B: TTFT / generation |
| --- | --- | --- |
| NUC01 (CPU) | ~3.2 s / ~8.5 tok/s | not measured |
| chiaminer01 (CPU) | ~0.25 s / ~24 tok/s | ~0.55 s / ~7.2 tok/s |
| omen01 (CPU) | ~0.15 s / ~47 tok/s | ~0.35 s / ~15 tok/s |
| Legion (GPU) | ~0.03 s / ~161 tok/s | ~0.06 s / ~79 tok/s |

- The same 1B model spans a factor of 19 in generation speed and ~100 in TTFT across these devices.
- The best backend was the CPU on three machines out of four. A short benchmark on first run would pick it better than a fixed GPU default.
- Quality depends on the model, not the hardware: the 4B translates correctly on every machine, the 1B on none.
- Large models should be blocked or discouraged before loading when RAM and VRAM are not enough. `assessModelFit` and `getSystemResources` exist in the SDK for this.

## 6. Using another machine on the home network

As of 0.19.0, delegated P2P inference (`startQVACProvider`, the `delegate` option of `loadModel`) has been removed: "Provider mode and DHT delegation are gone. Models load and run locally only." Two ways remain to use another machine.

### 6a. llama.cpp RPC through the SDK

Setup: omen01 runs `startRpcServer` (CPU, 16 threads), discovered by topic; chiaminer01 loads Qwen3 4B with `rpc-servers` and `devices: RPC0`, split by layer.

Prerequisites found along the way:
- the host must be a concrete private IPv4 address; `0.0.0.0` is rejected;
- `allowNonLoopbackHost: true` to accept LAN connections (no authentication or encryption: trusted LAN only);
- the default worker has no RPC provider: `rpcServerProvider` in `qvac.config.json` plus `npx @qvac/cli bundle sdk`;
- `libibverbs1` on both server and client, even without RDMA;
- discovery by topic took 21.4 s.

| Setup (Qwen3 4B) | TTFT | Generation |
| --- | --- | --- |
| chiaminer01 alone | ~0.55 s | ~7.2 tok/s |
| omen01 alone | ~0.35 s | ~14.8 tok/s |
| chiaminer01 → omen01 via RPC | ~1.35 s | ~5.3–5.5 tok/s |
| omen01 → its own RPC server | 0.8–2.1 s | 2.7–3.1 tok/s |

Investigation of the slowdown:
- Both machines are wired to the same gigabit switch; iperf3 showed 935 Mbit/s with no retransmissions.
- Ping was 1.7 ms, traced to CPU power-saving states on omen01 (0.44 ms with the CPU kept busy). My first estimate blamed per-token network round trips, but keeping both CPUs awake (`/dev/cpu_dma_latency=0`) did not improve the RPC result at all.
- omen01 calling its own RPC server, with no physical network, was even slower. The cost is in the RPC path itself, not the network.

RPC is a way to pool memory across machines for models that do not fit in one. It does not speed up a model that already fits.

### 6b. OpenAI-compatible server over HTTP

Setup: `qvac serve --openai --no-default` on omen01, models declared in `serve.models`, API key file. Client: `http-bench.js` (Node and fetch only, no SDK), `/v1/chat/completions` with streaming.

| Setup (Qwen3 4B) | TTFT | Generation |
| --- | --- | --- |
| chiaminer01 → omen01 via HTTP | ~0.54–0.60 s | ~13 tok/s |

- 88% of omen01's own speed and almost twice what chiaminer01 manages alone; the network adds ~0.2 s to TTFT.
- Same computers, model and network: RPC made delegation 25% slower, request/response made it 80% faster.
- The client needs no QVAC at all, so any OpenAI-compatible app can use it.
- The response does not include `usage`, so tokens were counted as SSE chunks.
- `qvac serve openai` is deprecated in favour of `qvac serve --openai`.

## 7. Clients for the home server

- A webview-based Android client (Chatbox) failed:
  1. the CORS preflight was rejected until `--cors-origin https://localhost --cors-origin http://localhost` was set (`*` and `capacitor://` are refused);
  2. with CORS configured, the streaming response still had no `Access-Control-Allow-Origin` header (checked with curl and an `Origin` header), so the webview discarded it.
- Responses API calls return `X-QVAC-Stub: responses-volatile`.
- A native Android client (ChatterUI) works over Tailscale with `/v1/chat/completions`; it returned 400 until the model name was set.
- Open WebUI in Docker on chiaminer01 works against the server through its Tailscale HTTPS name. The LAN IP did not work from the container, because the server listens on 127.0.0.1 and is published only with `tailscale serve`.

## Final setup

- omen01: `qvac serve --openai --no-default --host 127.0.0.1 --port 11434 --api-key-file …`, Qwen3.6 35B-A3B (`reasoning_budget: 0`) and Qwen3 4B on CPU, published inside the tailnet only with `tailscale serve --https=443`.
- Clients: ChatterUI on the phone over Tailscale, Open WebUI on chiaminer01 with a knowledge base synced from a folder.

## 8. SDK 0.22 (23 October 2026)

### Upgrade notes

- On the Legion (Windows), Node 22.13 still ran the SDK; `qvac bundle` needs `^22.21.0 || >=24.9.0`. Upgraded with `winget upgrade OpenJS.NodeJS.22`.
- `modelConfig.backend` must be an array (`['cuda']`). The release-notes example passes a string (`'cuda,vulkan'`), which fails validation.
- On the Legion, the registry download of Laya failed with "Invalid device file, was modified", the same error as the Qwen3 4B on 9 October. The message now suggests `fallbackSrc`.
- `fallbackSrc` only accepts a file identical to the registry one: the ggml-org Laya GGUF failed the checksum. Loaded directly as a path, it failed with "expected a laya model, got 'modern-bert'" (a different conversion).
- The same models downloaded without problems on omen01 (Linux), so the Laya tests below ran there, in a separate folder so the running `qvac serve` (0.21) was not touched.

### CUDA vs Vulkan (Legion, Qwen3 4B Q4_K_M, `/no_think`)

| Backend | Load | First prompt TTFT | Later TTFT | Generation |
| --- | --- | --- | --- | --- |
| `['cuda']` | 10.3 s | 1.45 s | ~50 ms | ~79–80 tok/s |
| `['vulkan']` | 8.2 s | 72 ms | ~50 ms | ~76–80 tok/s |

- No generation gain from CUDA on a 4B model: the limit is memory bandwidth, as in section 3.
- CUDA has a heavier first-prompt warm-up.
- The SDK stats only report `backendDevice: "gpu"`, so the run does not confirm which backend actually ran.

### Laya as a router for a home assistant (omen01, CPU)

Idea: before calling an LLM, a small decision model classifies each request as **action** (control the home, set a reminder), **search** (needs live internet data), **document** (about the user's own files) or **chat** (general knowledge, writing, maths). One `choice` question per request; three phrasings of the criteria:

- v1: short first attempt;
- v2: detailed descriptions with examples;
- v3: short descriptions of equal length, no examples.

**First run, 12 requests (multilingual 322M):** v1 9/12, v2 7/12. The detailed v2 looked worse.

**Second run, 40 requests (10 per intent), three models × three phrasings** (`laya-bench.js`, raw data in `omen01/laya-bench-omen01-2026-10-23.json`):

| Model | v1 | v2 | v3 | ms per decision |
| --- | --- | --- | --- | --- |
| Laya multilingual 322M | 27/40 | 25/40 | 27/40 | 62–95 |
| Laya 421M | 27/40 | 33/40 | 30/40 | 154–242 |
| Laya typed decisions 421M | 30/40 | 34/40 | 29/40 | 154–242 |

- The 12-case run pointed the wrong way: the detailed v2 hurts the small multilingual model but clearly helps both 421M models.
- Confidence matters more than accuracy, and its scale differs by checkpoint:
  - the multilingual 322M is often confidently wrong (wrong answers up to 95–98%), so no threshold makes it safe;
  - with v2, both 421M models keep wrong answers low (highest wrong answer at 45–46%). With a threshold of 0.45–0.5 they route about 20 of 40 requests immediately with no errors, and hand the other 20 to an LLM;
  - typed decisions spreads probabilities across options, so a 0.7 threshold would hand off every request. Thresholds have to be calibrated per model.
- Longer criteria cost time: ~155 → ~240 ms per decision, still below the Qwen3 4B time to first token on the same machine (~350 ms).
- All six errors of the best combination (typed decisions, v2) went to "chat", with 34–45% confidence.
- `decide()` with `states` (batch) took ~186 ms per request, slower than sequential calls (~139 ms).
- Asking two questions in one `decide()` call (intent + device, typed decisions 421M) took ~373 ms for a command, the same as two separate calls (~268 + ~144 ms after warm-up). The cost grows with the questions asked, so a router should ask the second question only when it is needed.
- Limits: 40 hand-written requests, one run, English only.

## 9. RTX 3060 and SDK 0.23 (3 November 2026)

omen01's GeForce GT 1030 (2 GB) was replaced by a second-hand RTX 3060 12 GB (Gigabyte Gaming OC). Idle: 8 W of 170 W, 31 °C. Driver 580.178.04, CUDA 13.0.

Side effect worth knowing: after the swap, the onboard Realtek network card (r8169) stopped at boot with `AER: can't recover (no error_detected callback)` and PCIe "UnsupReq" errors on its root port. `pcie_aspm=off` on the kernel command line fixed it.

### Qwen3 4B Q4_K_M through `qvac serve` (omen01)

Prompt: "Spiega in tre frasi cos'è un router di casa. /no_think" (about 70 tokens out), timed with curl, non-streaming. The first request after a start includes loading the model into VRAM.

| Setup | First request | Next requests | Server log |
| --- | --- | --- | --- |
| CPU, CLI 0.15 / SDK 0.21 | 5.7 s | | |
| RTX 3060, CLI 0.15 / SDK 0.21 | 9.2 s | 1.10 s | |
| RTX 3060, CLI 0.18 / SDK 0.23 | 4.1 s | 0.88 s | 69 tokens, 83.8 tok/s, TTFT 36 ms, `backend=gpu` |

- Only `"device": "gpu"` changed in `qvac.config.json`; GPU memory used: ~2.8 GB.
- Bandwidth estimate: 360 GB/s ÷ 2.5 GB ≈ 145 tok/s; measured 84 tok/s (~58%).
- 0.23's server log reports tok/s, TTFT and `backend=gpu` per request, but not CUDA vs Vulkan.

### Voice assistant (home-router on omen01, satellite on the Legion over Tailscale)

Whisper small Q8 (one instance per language), Supertonic 3 on CPU, real spoken questions in Italian. Times from the satellite's log.

| Whisper on | Speech to text |
| --- | --- |
| i7-10700K CPU, 8 threads | 2.35–2.43 s |
| GT 1030 | 1.09–1.33 s |
| RTX 3060 | 0.31–0.43 s |

| Question (RTX 3060) | From end of question to first spoken word |
| --- | --- |
| "Che ore sono a New York?" (answered from the server clock, no LLM) | 0.9 s |
| General question, reply spoken after the whole answer | 2.4 s |
| Same question, each sentence spoken as soon as the LLM finishes it | 1.4 s |

- The first question after starting home-router took 22.9 s (first use of every model); warming each model up at startup brought the first question to 2.4 s.
- Whisper's own language detection turned "che ore sono" into French ("que horas o no"); each device now declares its language.
- Qwen3 4B invented live data ("23 °C, cielo sereno" for Geneva in November) and once said that fish breathe with lungs: weather, news and prices now go to a web search after asking, and factual questions need a larger model.
- One run per question: orders of magnitude, not a benchmark.

### Registry error on Windows: root cause

"Invalid device file, was modified" ([tetherto/qvac#5407](https://github.com/tetherto/qvac/issues/5407)) came from `bare-fs`, not from a damaged store. A log line added to `device-file` on a failing run showed the file ID matching and the times negative:

```
{"ino":"43628621391516500","inode":43628621391516500,"mtime":-1894642065,"birthtime":-1894642070,"created":1793401687656}
```

`bare-fs` 4.5.5–4.8.3 computes `time.tv_sec * 1000` with `tv_sec` a 32-bit `long` on Windows, so the multiplication overflows. 4.8.4 casts to `int64_t`. After `npm update bare-fs`, the same store opened, with `mtime` 1793401687663. `registry-repro.js` had not shown this, because a cached model never opens the registry; `registry-open.js` lists the registry and always does.


## 10. Delegated inference over the QVAC mesh (7 November 2026)

The Legion asks, omen01's RTX 3060 answers, over the QVAC mesh (`@qvac/core` 0.11.4, `duck` TUI). No HTTP server, no API key, no port opened by hand: the Legion joined omen01's mesh with a device invite and picked the agent provided by omen01.

- omen01: `QVAC_MODEL=Qwen3.5-4B-Q4_K_M duck --headless --storage <dir>` (the 4B is what duck's device profile recommends for 12 GB of VRAM).
- Legion: `duck --storage <dir> --device-join <invite>`, then the omen01 agent. Both machines on the same home network.
- Prompt: "Spiega in tre frasi cos'è un router di casa." Figures as shown by duck on the asking device.

| Run | Time to first token | Generation | Tokens | Note |
| --- | --- | --- | --- | --- |
| 1st | 28.5 s | 48.6 tok/s | 129 | first use: model downloaded (2.7 GB) and loaded on omen01 just before |
| 2nd | 0.33 s | 65.1 tok/s | 207 | model already loaded |

- On omen01 the duck model sidecar held 4.4 GB of VRAM, next to `qvac serve` with Qwen3 4B (2.8 GB) and home-router's Whisper (1.4 GB): 8.8 of 12 GB in use.
- The reply streams back to the asking device as the model writes, thinking included.
- The first answer had two sentences instead of three; the second had three.
- One run each: orders of magnitude, not a benchmark. Not yet measured: the same question with duck local on omen01.

### HTTP reference: the same model through `qvac serve`

Same model (`QWEN3_5_4B_MULTIMODAL_Q4_K_M`, alias `qwen35-4b`, on the GPU of omen01), same prompt, `http-bench.js` with `RUNS=2`, streaming `/v1/chat/completions`. Time to first token counts reasoning tokens too, as duck does. duck was stopped to free VRAM.

| Path | Time to first token (2nd run) | Generation |
| --- | --- | --- |
| `qvac serve`, client on omen01 (loopback) | 89 ms | 70 tok/s |
| `qvac serve`, client on the Legion over Tailscale HTTPS | 104 ms | 71 tok/s |
| QVAC mesh, Legion asking omen01 (duck) | 327 ms | 65 tok/s |

- Over the home network, Tailscale HTTPS added about 15 ms to the first token; the mesh path about 240 ms. Generation speed is the GPU's in all three.
- The duck figures are those shown by duck (from the request to the first streamed chunk); `http-bench.js` measures from the HTTP request. Close, not identical methods.
- With no reasoning limit, `qwen35-4b` in `qvac serve` often spent its whole token allowance thinking (990 tokens, no answer); one run in four answered. duck limits the thinking and always answered. A `reasoning_budget` in the serve config is the next thing to try.
- CLI 0.18 checks the Host header: requests through `tailscale serve` got `403 host_not_allowed` until the tailnet name was added to `serve.allowedHosts`.
- One or two runs per path.

### Getting there on Windows

- `duck` on Windows needs `bare` called directly (`bare <npm global>/@qvac/core/tui/index.mjs`), as the shim looks for `bare.exe`.
- The TUI then failed with "worker closed before ready": `tui/boot.mjs` builds the harness entry with `new URL(import.meta.resolve(...)).pathname`, which on Windows gives `/C:/Users/...`; the loader then looks in `/C:/C:/Users/...`. Using `fileURLToPath(...)`, as the next line of the same file already does, fixed it on the Legion.
- A device join started while the TUI was failing did not complete, and the Legion stayed on its own mesh ("membership 1", no peers in `/doctor`); joining again after the fix worked.

## 11. BotPsy-0.8B as the router of a home assistant (11 November 2026)

[BotPsy-0.8B](https://huggingface.co/qvac/BotPsy-0.8B-GGUFs) (Tether, tool calling, Q8_0, 0.81 GB) through `qvac serve` on the RTX 3060 (explicit `src` entry, `tools: true`, `ctx_size` 8192), on the same 40 English requests used to choose Laya as home-router's router (10 per intent: action, search, document, chat). The intents become tools: `control_device(device, action, room?, value?)`, `web_search(query)`, `search_documents(query)`; no tool call means chat. Sampling requested as the model card recommends (temperature 0.3, top_p 0.95, top_k 20, presence_penalty 1.5); `top_k` was not applied, see the correction below. One warm-up request per mode, then one run of the 40. Script: `botpsy-route-bench.mjs`.

*Correction, 18 December 2026:* `qvac serve` drops `top_k` from the request without a warning, so every BotPsy run in this section and in section 12 used the default `top_k` (40 according to the LLM addon's documentation), not 20. The server log of 11 November confirms it: the parameters passed to the SDK were temperature, top_p, presence_penalty, the token limit and the reasoning budget. `presence_penalty` was applied, although the same log says "Ignoring unsupported param: presence_penalty". The figures are unchanged; they were not measured again with `top_k` 20. Still the same in CLI 0.23.

| Router | Right | action | search | document | chat | Time per request | Also gives |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Laya typed decisions 421M (CPU, 23 Oct) | 34/40 | 8-9/10 each (see section 8) | | | | 242 ms mean | intent only; the device needs a second `decide()` |
| BotPsy, thinking on (GPU) | **37/40** | 10/10 | 10/10 | 8/10 | 9/10 | 813 ms median, 1,260 ms mean | device, action, room, value |
| BotPsy, thinking off (GPU) | 30/40 | 9/10 | 7/10 | 4/10 | 10/10 | 466 ms median, 576 ms mean | same |

- With thinking on, BotPsy routed better than Laya and filled the arguments of every command: 10/10 devices right, rooms and values included ("Dim the kitchen lights to 30 percent" → `lights`, `dim`, `kitchen`, `30`). Its three errors were two personal documents sent to web search and "Explain how a heat pump works" sent to search instead of answered.
- Thinking off is faster but worse: it answered most document and live-information requests with "I don't have access…" instead of calling the tool.
- It is 3-5 times slower than Laya per request, on a GPU against Laya on the CPU. For a voice assistant that is the cost of one more sentence of latency, unless BotPsy only handles the requests Laya is unsure about.
- An earlier 8-case check in Italian and French: 7/8 right; it read "Che tempo fa a Ginevra?" as a question about the time, and answered small talk badly (it is a tool caller, not a chat model).
- One run per mode: orders of magnitude, not a benchmark. Laya's figures are from its own run of 23 October.

### The same comparison in Italian (11 November 2026)

The 40 requests translated into Italian (`route-cases-it.json`), same tools, same English tool descriptions and system prompt, same sampling; Laya rerun on the same day in both languages with home-router's `route-eval.js` (threshold 0.45). One run each.

| Router | Language | Right | action | search | document | chat | Sent directly (p ≥ 0.45) | Time per request |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Laya | English | 34/40 | 9/10 | 8/10 | 8/10 | 9/10 | 20/40, 0 wrong | 253 ms mean |
| Laya | Italian | 19/40 | 3/10 | 4/10 | 2/10 | 10/10 | 5/40, 0 wrong | 267 ms mean |
| BotPsy, thinking on | Italian | **34/40** | 10/10 | 10/10 | 8/10 | 6/10 | n/a | 1,217 ms median, 1,436 ms mean |
| BotPsy, thinking off | Italian | 25/40 | 9/10 | 4/10 | 2/10 | 10/10 | n/a | 486 ms median, 535 ms mean |

- Laya does not carry over to Italian: almost everything falls to `chat` with p between 0.33 and 0.43, so only 5 of 40 requests clear the threshold. Its confidence is honest (no wrong direct route in either language), so in Italian it would hand nearly all traffic to the fallback.
- BotPsy with thinking keeps 34/40 in Italian. Its errors go the other way from Laya's: two personal documents and four plain chat questions (heat pump, risotto recipe, capital of Australia, a joke) sent to `web_search`, often with the query translated into English.
- Argument errors the route score does not count: "Spegni le luci in salotto" and "Spegni il riscaldamento" came back as `action: "on"` in both modes (the opposite command), and "Apri la porta del garage" as device `door` with thinking on. A router that executes actions needs a check on the verb (spegni/off, accendi/on) or Italian tool descriptions before it is trusted with devices.
- Thinking off in Italian answers live and document requests with "I non ho accesso…", mixing English and Italian.
- One run per mode and language: orders of magnitude, not a benchmark.

English rerun of BotPsy on the same evening, for a same-day comparison with Laya:

| Router | Language | Right | action | search | document | chat | Time per request |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BotPsy, thinking on | English | **38/40** | 10/10 | 10/10 | 8/10 | 10/10 | 976 ms median, 1,309 ms mean |
| BotPsy, thinking off | English | 29/40 | 9/10 | 6/10 | 4/10 | 10/10 | 470 ms median, 578 ms mean |

- With thinking on, every argument was right in English: "Turn off" gave `off`, "Dim … to 30 percent" gave `dim`, `kitchen`, `30`, the garage door gave `garage`. The inverted verb is an Italian problem, so Italian tool descriptions (or a verb check) are the first thing to try.
- Its only errors were two personal documents (car insurance, washing machine warranty) sent to web search, as in Italian and in the first English run (37/40).
- With thinking off, "Dim the kitchen lights to 30 percent" came back as `action: "off"` without the room: counted as a right route, but it would switch the lights off.
- From English to Italian BotPsy with thinking loses 4 points (38 → 34); Laya loses 15 (34 → 19).

### Laya first, BotPsy when Laya is unsure (12 November 2026)

home-router's `second-router` branch: Laya decides when p ≥ 0.45, otherwise BotPsy with thinking picks the route. Compared with the runs above, the BotPsy system prompt and tool descriptions were rewritten: multilingual device names, and two explicit rules ("questions about the user's own documents… use search_documents, never web_search"; "general knowledge, explanations, recipes, jokes and writing help need no tool"). Measured with home-router's `scripts/route-eval.js` against the running `qvac serve`, one run per language.

| Language | Laya alone | Sent to BotPsy | Hybrid | BotPsy time (mean) |
| --- | --- | --- | --- | --- |
| English | 34/40 | 20/40 | **40/40** | 1,054 ms |
| Italian | 19/40 | 35/40 | **40/40** | 1,435 ms |

- Every device was right in Italian too, including "Apri la porta del garage" → `garage` (the garage rule in home-router did not have to step in, as far as the table shows).
- The two rules fixed exactly the errors seen above (documents and plain questions sent to web search), and they were written after seeing those errors on these same 40 requests: the 40/40 is a fit to this set, not a held-out score. A new set of requests is needed to know how well it generalises.
- Average time per request: about 0.25 s when Laya is sure, 1–3 s when BotPsy decides; in Italian that is most requests.

## 12. SDK 0.24 and CLI 0.19 on omen01 (16 November 2026)

Upgraded in place from SDK 0.23 / CLI 0.18 (`npm install @qvac/sdk@0.24.0`, `npm install -g @qvac/cli@0.19.0`, restart). Same `qvac.config.json`, 11 preloaded models.

*Note, 18 December 2026:* from this day until 9 December `qvac serve` ran the worker bundled here, built with SDK 0.24. CLI 0.19 depends on the same SDK version, so the measurements of that period are SDK 0.24 measurements. The two differed only for a short time on 9 December, after the upgrade to CLI 0.22 (see the setup note in section 13).

- **The worker bundle must be regenerated.** After the upgrade every preload failed with `qvac/worker.entry.mjs was generated by an older @qvac/sdk. Run qvac bundle sdk again`, while the server still opened its port and answered `/v1/models` with 200. `qvac bundle sdk` then a restart fixed it. The worker now runs under `bare-sidecar` (`qvac/worker/index.bundle`), no longer `bare-runtime`.
- **The default port is now 11435**; the unit passes `--port 11434` explicitly, so nothing changed here.
- **EmbeddingGemma was downloaded again** although the complete file (6 Nov, 328,577,056 bytes) was in `~/.qvac/models`, and the download timed out after 3 min 16 s (`REQUEST_TIMEOUT`, 65 MB of 333 MB). Unlike section 9 and 10's cases, the cached file was not touched: the download went to a separate `<hash>.part` file with a different hash prefix, and the log said "Keeping blob blocks for resume". Fixed by an explicit `src` entry (`type: llamacpp-embedding`) on the local copy: loaded in about 1 s.
- Load times after the fix, one restart: 35B 18 s, Qwen3-4B 7 s (registry, cached), Qwen3.5-4B 5 s, EmbeddingGemma 1 s, Whisper ×3 about 1 s, Supertonic ×3 about 1 s each, BotPsy 2 s; port open 36 s after start. VRAM 10.4 GB as before.
- New in CLI 0.19 (from the package, no release notes yet): `--enable-admin` with `GET /qvac/v1/runtime/state`, suspend/resume and a list of the models actually loaded (with the SDK's `getLoadedModelInfo()`); tool-call events in streaming; a disk KV cache for `/v1/responses` (24 h TTL, 4 GiB); `qvac bundle sdk --target react-native` writes Bare Kit and the native addons into `android/` and `ios/`.
- **BotPsy routing, Italian, on 0.24** (same script, cases and sampling as section 11): thinking 36/40 (action 10, search 10, document 8, chat 8), median 1,057 ms; no thinking 23/40, median 493 ms. Section 11 on 0.23: 34/40 and 25/40. Within single-run noise; the same two documents go to web search, and "Spegni" still comes back as `action: "on"`. The first warm-up request took 11 s (KV cache / graph build), against about 1 s before.

## 13. Ternary Bonsai 2.5 27B as HealthFile's answer writer (10 December 2026)

[Ternary Bonsai 2.5 27B](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) (PrismML, ternary weights, `Q2_0`, 7.67 GB) in place of Qwen3.5-4B Q4_K_M (2.7 GB) as the model that writes the answers of [HealthFile](https://github.com/cloudeeo/healthfile)'s Ask: the 40 questions of `corpus/questions.json` on the demo archive (a fictional family), checked by `scripts/measure-ask.mjs` for the cited document, the expected numbers and words, "not found" when the archive does not hold the answer, and the fixed doctor answer for advice. Same day, same stack: CLI 0.22 / SDK 0.26 (`@qvac/llm-llamacpp` 0.77), RTX 3060, `qvac serve` on loopback; both models `ctxSize` 16384, `reasoningBudget` 0, temperature 0, `max_tokens` 600, JSON output. The embedder (EmbeddingGemma, CPU) and the retrieval are the same in both runs; only the writer changes.

The file is the one the SDK registry lists as `TERNARY_BONSAI_2_5_27B_MULTIMODAL_Q2_0` (same sha256, `84496171…b3b9fa`), downloaded from Hugging Face and loaded with an explicit `src` entry, without the vision projector. Bonsai and Qwen3.5-4B do not fit on the 12 GB card together with the other preloaded models, so Bonsai ran in a window with a temporary config: only Bonsai on the GPU and EmbeddingGemma on the CPU.

| Writer | Right | Mean, first pass | Mean, second pass | fact | trend | list | absent |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-4B Q4_K_M | 40/40 | 2.5 s | **1.8 s** | 1.9 s | 2.2 s | 2.4 s | 1.8 s |
| Ternary Bonsai 2.5 27B Q2_0 | 40/40 | 6.6 s | **6.3 s** | 6.8 s | 7.3 s | 8.5 s | 6.2 s |

Per-kind times are from the second pass. Advice questions (4 of 40) get a fixed answer without the model (0.0 s) and are counted in the overall mean.

- Both got every question right, in both passes: Bonsai 27B is not more accurate than the 4B on this set, because the 4B already scores 40/40. A harder question set is needed to see a difference in quality.
- Bonsai is about 3.5 times slower per answer (6.3 s against 1.8 s at steady state).
- First request after a start: 26.5 s for Qwen3.5-4B, 17.7 s for Bonsai; both runs' second questions were back at the usual time.
- Bonsai on the 3060: loaded in 9 s; 8,227 MiB of VRAM for the QVAC worker after loading, 8,622 MiB peak for the whole card during the 40 questions; about 28 tok/s on a short answer (101 tokens in 3.6 s including a 26-token prompt, three identical runs). A 27B model fits on a 12 GB card with about 3.5 GB to spare, which a 4-bit 27B (about 16 GB) would not.
- Qwen3.5-4B's 40/40 and 1.8 s match its first measurement on 29 November (SDK 0.24).
- Two passes per model: orders of magnitude, not a benchmark.

Setup note: `qvac serve` uses the worker bundle that `qvac bundle sdk` writes to `./qvac/` when it starts from a directory that holds one, not the SDK of the installed CLI. On omen01 that was the SDK 0.24 bundle of section 12, so after the CLI upgrade to 0.22 (SDK 0.26) on 9 December the server kept running the 0.24 worker, which rejected the new config of the Parakeet model with "Invalid input". Moving `./qvac/` away fixed it; since then the worker comes from the CLI's own SDK.

## 14. TranscribePsy2 in Italian (10 December 2026)

Tether released TranscribePsy2 on 10 December: [TranscribePsy2-0.6B](https://huggingface.co/qvac/TranscribePsy2-0.6B-ggufs) (fine-tuned from Parakeet-TDT-0.6B-v3, 25 languages) and [TranscribePsy2-250M-EU-sub](https://huggingface.co/qvac/TranscribePsy2-250M-EU-sub-ggufs) (8 languages, same size as the first generation). Compared in Italian with the first generation (TranscribePsy-250M-EU-sub, the Parakeet model `qvac serve` already ran on omen01) and with Whisper small Q8_0 (home-router's speech recognition).

- **Setup.** CLI 0.22 / SDK 0.26, RTX 3060. The Q8_0 GGUFs from Hugging Face (sha256 as in each repo's `SHA256SUMS`) load as an explicit `src` entry with `type: parakeet-transcription`, the same entry as the first generation: no SDK change needed (they are not in the SDK 0.26 registry). Each Parakeet model ran alone in a temporary `qvac serve` on another port; Whisper small ran in the main server. Requests to `/v1/audio/transcriptions`, one at a time, one run per model and set.
- **Sets.** The Italian test split of [FLEURS](https://huggingface.co/datasets/google/fleurs) (865 read sentences, 3.5 h, not among TranscribePsy2's listed training data), and 20 sentences recorded by me with the Windows recorder (48 kHz stereo, converted to 16 kHz mono): commands for home-router and questions to HealthFile about its fictional demo family, 190 words.
- **Scoring.** Word error rate against the reference, lower case, punctuation removed, apostrophes split; digits, times, "mg" and "17x23" written out as Italian words on both sides, so "19" and "diciannove" count as the same word. Without the number step every model scores 0.1–0.6 points worse on FLEURS.

| Model | Size | FLEURS it (865) | My voice (20) | Time per sentence, FLEURS (median / p95) |
| --- | --- | --- | --- | --- |
| Whisper small Q8_0 | 0.3 GB | 7.58 % | 23.7 % | 242 / 384 ms |
| TranscribePsy 250M-EU-sub (first generation) | 0.3 GB | 4.21 % | 14.2 % | 47 / 81 ms |
| **TranscribePsy2 250M-EU-sub** Q8_0 | 0.3 GB | **3.32 %** | **9.5 %** | 49 / 89 ms |
| **TranscribePsy2 0.6B** Q8_0 | 0.75 GB | **2.18 %** | **6.3 %** | 67 / 603 ms |

- The 250M v2 makes 21 % fewer errors than the first generation on FLEURS and a third fewer on my voice, at the same size and speed. It replaced the first generation in `qvac serve` on omen01 the same day (one line of config: the file path).
- The 0.6B roughly halves the first generation's errors on both sets. Its slow tail (p95 0.6 s) is probably memory: at load the SDK warned that it needed 2,161 MiB of GPU memory with 1,342 MiB free, next to the 10.5 GB of models already loaded. It needs a less crowded card to be measured fairly.
- Whisper small is much worse on my voice than on FLEURS ("Pernotano vista l'ottor Ferrante" for "Prenota una visita dal dottor Ferrante"), and looped once on FLEURS ("preferisce tapee preferisce tapee…").
- Remaining errors of the 0.6B on my voice are medical words ("polesterolo", "emogludvina") and "Hey" written "Ehi" (counted as an error, though it is the Italian spelling).
- On a single 15 s clip used before (`claudio.wav`, 32 words) Whisper small made 1 error and the Parakeet models 4–8, mostly "Hey Jarvis". One clip is an example, not a measurement; the 20-sentence set above is the one to go by, and it is still small (190 words).

## 15. Qwen3.5-4B in place of BotPsy as the second router (11–12 December 2026)

Since section 11, home-router routes with Laya first and asks a tool-calling model when Laya is unsure (p < 0.45). In Italian that is most requests, and in daily use the BotPsy step took several seconds, not the 1.2 s of the 40-request benchmark. This section measures why, and replaces BotPsy with Qwen3.5-4B Q4_K_M without thinking, the model already loaded as Jarvis's and HealthFile's LLM.

- **Setup.** CLI 0.22 / SDK 0.26, RTX 3060, `qvac serve` on loopback. BotPsy-0.8B Q8_0 as in section 11 (`tools: true`, `ctx_size` 8192). Qwen3.5-4B Q4_K_M with `tools: true` added to its existing entry (`ctxSize` 16384, `reasoningBudget` 0). Same sampling for both (temperature 0.3, top_p 0.95, presence_penalty 1.5) and the same three tools. The requests also asked for `top_k` 20, which `qvac serve` drops (see the correction in section 11), so both models used the default.
- **Sets.** The 40 Italian requests of section 11 (`route-cases-it.json`, 10 per intent), sent by `botpsy-route-bench.mjs` with section 11's short system prompt. And the text of the 20 sentences of section 14 (home commands, a weather question, arithmetic, questions about the fictional demo family, small talk), sent with home-router's own request (the system prompt and tool descriptions rewritten on 12 November). The 20 sentences have no labels: they show time, and routes only as examples.
- One run per configuration unless two are shown.

### Why BotPsy was slow on real requests

BotPsy with thinking, on the 20 sentences: 0.8–11.5 s per request, median 3.4 s. It generated about 150 tokens per second, and 117–1,778 tokens per request (median about 535): the length of the reasoning is the whole cost. The longest was "Apri la porta del garage e chiudi le tapparelle della camera" (1,778 tokens, 11.5 s). home-router's 8 s timeout cut one request ("Quanto fa diciassette per ventitré?") and fell back to Laya.

On the short benchmark requests it was as fast as in November and more accurate:

| Router | Italian 40 | Median | Mean |
| --- | --- | --- | --- |
| BotPsy, thinking on (11 Nov, section 11) | 34/40 | 1,217 ms | 1,436 ms |
| BotPsy, thinking on (11 Dec) | **39/40** | 1,179 ms | 1,457 ms |
| BotPsy, thinking off (11 Dec) | 22/40 | 486 ms | 552 ms |

- Thinking off is fast (median about 0.6 s on the 20 sentences) but sends the weather, reminders, the timer and the rental contract to chat.
- A reasoning budget in between does not work: with `reasoning_budget: 256` BotPsy still generated up to 1,249 tokens. `qvac serve` honours 0 (off) and -1 (unlimited) only.

### Qwen3.5-4B without thinking

| Router | Italian 40 | action | search | document | chat | Devices | Median | Max |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-4B, no thinking, `max_tokens` 160 | **40/40** | 10/10 | 10/10 | 10/10 | 10/10 | 10/10 | 779 ms | 2,707 ms |

- A tool call is short: 33 tokens median, 64 at most (two-command sentences reached 88–96 tokens). Time by intent: document 0.69 s, search 0.74 s, action 0.99 s on average.
- Chat is the slow case (2.0 s mean): with no tool to call, Qwen starts answering the question itself until `max_tokens` (without a cap, up to 887 tokens in a CPU run).
- The fix is in how the request is read. `qvac serve` streams plain text at once but sends a tool call whole at the end, so the first text means "no tool call, chat" and the request can be aborted there. In 80 answers (40 cases on the CPU and on the GPU) Qwen never wrote text before a tool call. Aborting the stream stops generation in `qvac serve`: a short request right after an aborted long one had its first token in 119 ms (86 ms without the aborted one).

The 20 sentences (BotPsy: one run, as above; Qwen3.5-4B: streamed and aborted at the first text, two runs):

| Router | Median | Max | Tool calls | Chat |
| --- | --- | --- | --- | --- |
| BotPsy, thinking on | 3.4 s | 11.5 s | 0.8–11.5 s | 1.0–5.9 s |
| **Qwen3.5-4B, no thinking, streamed** | **0.35 s, 0.34 s** | **2.2 s, 1.9 s** | 0.75–1.2 s (1.6–2.2 s with two commands) | 0.31–0.35 s |

Through home-router's own code (`secondOpinion()` in `server/second.js`, with streaming and abort) on the 40 Italian requests: Qwen3.5-4B 39/40, median 763 ms, max 1,301 ms (one manual question sent to chat instead of documents); BotPsy with thinking 40/40, median 991 ms, max 3,531 ms. Laya's own step (about 0.25 s) comes on top in both cases.

- Routes on the 20 sentences differ from BotPsy's in two places: questions about the family's health went to `search_documents` or chat (BotPsy: chat), and "Prenota una visita dal dottor Ferrante" went to chat (BotPsy: a reminder). Neither router is right by a label here; Jarvis has no health records, which live in HealthFile.
- Cost: Jarvis's answers, its router and HealthFile now share one model, so their requests queue. A routing decision and the answer that follows were already sequential.
- home-router switched on 12 December (`SECOND_MODEL=qwen35-4b`, `SECOND_THINK=0`).

Jarvis by voice, same recordings, two runs each (total from the WAV upload to the end of the spoken reply's synthesis):

| Request | BotPsy router (11 Dec) | Qwen3.5-4B router (12 Dec) |
| --- | --- | --- |
| "Accendi la luce in cucina e abbassa il riscaldamento a 19 gradi" | 6.1 s, 4.3 s | 2.8 s, 2.7 s |
| "Quanto fa diciassette per ventitré?" | 9.1 s (timeout, Laya's fallback), 6.8 s | 1.2 s, 1.8 s |

Both 4B models still answered 17 × 23 wrongly, so arithmetic is now computed by home-router itself (0.44 s end to end, numbers spelled out for the voice).

## 16. Qwen4-35B-A3B against Qwen3.6-35B-A3B on the CPU (18 December 2026)

[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) (released 3 December) next to the Qwen3.6-35B-A3B already used on omen01. Both are mixture-of-experts models with about 3B active parameters.

- **Setup.** omen01 (i7-10700K, now 48 GB RAM), CLI 0.22 / SDK 0.26 (`@qvac/llm-llamacpp` 0.77). A second, temporary `qvac serve` on loopback, one model at a time, `device: cpu`, `ctxSize` 8192, `reasoningBudget` 0, temperature 0, no vision projector. The everyday services stayed up but were not under load.
- **Files.** unsloth `UD-Q4_K_M` for both, sha256 checked against Hugging Face. Qwen3.6: 22.1 GB. Qwen4: 35.2 GB in two shards, of which 11.5 GB is one tensor, the per-layer n-gram embedding table. `Q4_K_XL` is 1 GB larger; the same quantization as the Qwen3.6 file makes the comparison fairer.
- **Memory limit.** 34 GiB for the test process, page cache included.

### It loads, and the n-gram table stays on disk

Qwen4 loaded without any special option. Its GGUF declares the architecture `qwen4exp`, which this SDK knows. The shard that holds only the n-gram table had 4 KB in RAM after loading and 64 MB after 100 requests, out of 11.5 GB. So a 35.2 GB file needs less memory than the 22.1 GB one:

| | Qwen3.6-35B-A3B | Qwen4-35B-A3B |
| --- | --- | --- |
| File on disk | 22.1 GB | 35.2 GB |
| Port open after start, model file not in the page cache (two starts) | 16.7 s, 15.9 s | 14.4 s, 14.6 s |
| Worker's own memory (anonymous) after loading | 11.7 GiB | **7.2 GiB** |
| Model file mapped in RAM after loading (reclaimable cache) | 20.8 GiB | 22.2 GiB |
| Lowest available memory on the machine, long run | 28.1 GiB | 33.0 GiB |

### Speed

| | Qwen3.6-35B-A3B | Qwen4-35B-A3B |
| --- | --- | --- |
| First request after a start, one short answer (two starts) | 1.5 s, 1.5 s | 2.8 s, 2.7 s |
| Generation, 256 tokens (two starts, three runs each) | 10.1, 10.2 tok/s | 7.9, 8.2 tok/s |
| Voice question, median total, first / second pass | 3.9 s / 3.9 s | 5.3 s / 5.3 s |
| HealthFile question, first one | 57.8 s | 81.4 s |
| HealthFile question, median of the other 35 | 39.3 s | 55.5 s |
| Reading the prompt (median of the HealthFile questions, about 2,450 tokens) | 73 tok/s | 54 tok/s |

Qwen4 generates about 20 % fewer tokens per second, reads the prompt about 26 % slower, and writes longer answers (median 65 tokens against 51 on HealthFile). On a question with documents the wait is mostly prompt reading: 33 s and 45 s before the first token.

### Answers

Two existing sets: 30 voice-assistant questions (arithmetic, facts, dates, live data the model must refuse to invent, units, three languages; two passes) and HealthFile's 40 questions about a fictional family (one pass, same retrieval and prompts for both models; 4 of the 40 are advice questions answered by a fixed rule, not by the model).

| | Qwen3.6-35B-A3B | Qwen4-35B-A3B |
| --- | --- | --- |
| Voice, automatic check | 27/30, 27/30 | 29/30, 29/30 |
| Voice, after reading the answers | 29/30 | 29/30 |
| HealthFile | 39/40 | 40/40 |

- The automatic check rejected two correct Qwen3.6 answers for their spelling ("trecento novantuno", "one hundred thirty two").
- Qwen3.6's real mistake: three and a half hours are "225 minutes". In HealthFile it translated a laboratory's name ("Laboratoire Exemple" became "Laboratorio Exemple").
- Qwen4's mistake: it answered "Quanto fa 15 per 12?" in English. The number was right.
- Qwen4 adds details nobody asked for, and the check does not see them. One was false: Jupiter's diameter is not "more than double all the other planets put together" (that is its mass).
- Both models gave word-for-word the same voice answers in the two passes.

One or two questions out of 70 do not separate the models: **on these sets there is no measurable gain in quality, and Qwen4 is slower.** Thinking was off for both; with thinking, long contexts or images the result may differ.

### Limits

- One HealthFile pass per model, and always Qwen3.6 first.
- In the long runs both processes touched the 34 GiB limit, so the kernel dropped some page cache. The model files stayed in RAM and generation speed did not drop, but a higher limit would be cleaner.
- Filling the page cache pushed about 2.7 GB of other processes' idle memory to swap, although more than 28 GiB stayed available throughout.
