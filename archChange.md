# JanVaani: Architecture for 10,000 concurrent calls with intelligent tool calling

*Status: proposal. Nothing in this document is implemented yet.*
*Based on the code on branch `toolcalling-v3`. The old `docs/` and `docs-2/` folders were deliberately not used.*

---

## 0. The short answer

**Can the bot we have today handle 10,000 concurrent calls? No, not as it is deployed.**
- Today, all calls on a pod share one Python process and one event loop.
- That pod gets 1 CPU. The LLM is one GPU that can think for 32 calls at once.
- The context window (8,192 tokens) is nearly full before the caller says a word.

**Can it be made to handle 10,000, including when Vobiz/Plivo are not in the picture? Yes.** It needs five layers, each able to scale on its own:

1. **Edge.** Accepts connections: WebRTC for apps and web, telephony when present. Authenticates them and limits how fast new sessions start.
2. **Bot workers.** Many small Pipecat processes. Each takes only as many calls as it can serve, and each call stays on one worker.
3. **Tool Gateway.** One place for caching, request coalescing, per-tenant limits and SSRF safety on every customer API call.
4. **Search layer.** Retrieval and ranking are done by code and a search index. The LLM never reads 100 pages.
5. **LLM fleet.** vLLM with prefix caching and cache-aware routing. The LLM only talks: it gets the top 3–5 results as about 500 tokens.

**The key idea: the intelligence is in the split.**
- The LLM does the parts that need language: understanding what the caller wants and saying the answer.
- Code does the parts that need data: filtering 10,000 jobs, counting, ranking.
- The pipeline keeps the caller engaged while that happens.

Big products work this way too. Search engines don't send 10,000 rows to an LLM; they retrieve, rank and show the top few.

---

## 1. What the code does today (facts, with references)

### Process and deployment
- One uvicorn process, one event loop, no workers: `voice_2_voice_server/api/server.py:739-761`.
- Kubernetes pod: CPU limit `1`, 4 GiB memory, HPA 1–5 replicas on CPU, `terminationGracePeriodSeconds: 30`, no preStop hook: `deployments/base/deployment.yaml`, `deployments/overlays/prod/hpa.yaml`.
- No admission control (no limit on calls per pod), no drain on shutdown, and `/health` returns a fixed JSON body. Calls can last 600 s, so any deploy or scale-down cuts live calls.
- `/browser/agent/{agent_id}` accepts any WebSocket with **no authentication** (`api/server.py:667-670`). With direct clients, anyone who knows an agent ID could open unlimited sessions and use up STT, LLM and TTS capacity.

### Tool calling path
The flow is Bot config → `tool_registry.build_custom_tool_schemas_and_handlers` → Pipecat `register_function` → handler → `tool_executor.execute_tool_call` → customer API → trimmed result → LLM → TTS.

**Good and worth keeping:**
- Confirmation state machine and idempotency keys.
- Per-call session credentials.
- SSRF checks.
- The 404 response treated as an answer.
- Hold messages spoken by the pipeline rather than the model (`_run_hold_messages`).
- Analytics collector.
- NCS master-data normalisation.

**Scale problems:**
- `utils/tool_executor.py` makes each HTTP attempt with `requests` inside `asyncio.to_thread`, with no connection pool. It uses the same ~32-thread pool as Bhashini/Triton STT, so slow customer APIs slow down speech recognition for every call on the pod.
- `response.content[:256KB]` downloads the **entire** body before cutting it. A 50 MB response uses 50 MB of memory.
- The SSRF check resolves DNS, then `requests` resolves it again. An attacker can change the answer between the two lookups (DNS rebinding).
- `utils/backend_utils.py`: `async def` functions call blocking `requests` directly on the event loop:
  - the agent config fetch (done twice per call, never cached)
  - meeting creation
  - `fetch_shared_tool`, once per tool reference per call (`tool_registry.py:1594`)
  - `fetch_integration_key`, on every authenticated tool call

  While any one of these waits, every call on that process stalls.
- Large-result logic exists but is **NCS-only and hardcoded by parameter names**:
  - `_filter_job_results_by_location`, `_rerank_job_results_by_keyword` and `_trim_result_for_llm` (5 items, 6,000 characters).
  - It fetches one 100-row page and fully sorts it.
  - Another tenant cannot configure any of it.
- Start-of-call tool results are added to the LLM context **untrimmed** (`api/bot.py:904-916`) and resent on every turn.
- No limits per tenant: no bulkhead, no circuit breaker, no rate limit. One department's slow API hurts every caller on the pod.

### LLM
- `llm_server/server.py` runs Qwen3-8B FP8 on one GPU with:
  - `MAX_NUM_SEQS = 32`: at most 32 calls can be thinking at once.
  - `MAX_MODEL_LEN = 8192`.
  - Chunked prefill enabled.
- `prompt.txt` is about 26,000 characters, roughly 6,000–7,000 tokens. Add the tool schemas and very little room is left in 8,192 tokens for conversation history and tool results. A single 6,000-character trimmed tool result is about 1,500–2,000 tokens. **The context budget already limits us, not just concurrency.**
- The LLM client is created per call (`api/bot.py:527`), so each call opens its own connections.

---

## 2. Target architecture

```
                   ┌──────────────── EDGE ────────────────┐
 Mobile / Web  ──► │ WebRTC (Opus) via self-hosted LiveKit │   JWT per session (tenant, bot, expiry)
 apps              │ SFU + coturn TURN (UDP / TLS 443)     │   rate limit on new sessions
                   │                                       │   per IP and per tenant
 Phone (optional)─►│ Vobiz / Plivo WebSocket  ─► L4 LB     │   (existing path, unchanged)
                   └──────────────────┬────────────────────┘
                                      │ dispatch to a worker that has room
                   ┌──────────────────▼────────────────────┐
                   │ BOT WORKERS (Pipecat, many processes)  │  each process: MAX_CALLS cap,
                   │ STT ─► LLM turn ─► TTS  (unchanged)    │  /ready = 503 when full or draining
                   │ tool handler ─► Tool Gateway client    │  a call stays on one process
                   │ per-call memory: results, credentials  │  drain on SIGTERM (≥15 min)
                   └───────┬──────────────────────┬─────────┘
                           │                      │ prompts (static prefix first)
       ┌───────────────────▼─────────┐   ┌────────▼───────────────────────────┐
       │ TOOL GATEWAY (library inside│   │ LLM FLEET                           │
       │ worker; its own service later│   │ vLLM replicas, prefix caching on,   │
       │  • L1 LRU + L2 Redis cache  │   │ routed by bot_id (cache-aware),     │
       │  • singleflight coalescing  │   │ thinking OFF, max_num_seqs 128-256  │
       │  • bulkhead + breaker per   │   └─────────────────────────────────────┘
       │    (tenant, host)           │
       │  • SSRF: IP pinning / egress│
       │    proxy                    │
       │  • response_processing      │
       └──────┬──────────────┬───────┘
              │              │
   ┌──────────▼───┐   ┌──────▼──────────────────────┐
   │ SEARCH INDEX │   │ CUSTOMER APIs (NCS, others)  │
   │ OpenSearch / │◄──│ live: personal data + writes │
   │ Qdrant       │   │ catalog sync: every 15-60min │
   │ BM25+vector  │   └──────────────────────────────┘
   │ + reranker   │
   └──────────────┘
```

### Why this shape (lessons from WhatsApp, Discord, LiveKit and Pipecat Cloud)
- **Keep connection handling separate from bot logic.** Discord's gateway is separate from its business logic, and WhatsApp's connection servers only hold connections. For us, the edge (SFU/telephony) holds media and the bot workers hold the conversation.
- **Few calls per process, many processes.** Pipecat Cloud runs one call per instance. LiveKit runs one process per job and plans for 10–25 voice agents per 4-core/8 GB worker. Python has a GIL, so a CPU spike (VAD, a big JSON parse) stalls every call on the same event loop. Keep that group small.
- **Admit calls by load and drain before shutting down.** In Discord's March 2026 voice outage, half the session pods were killed without draining. The reconnect storm then overwhelmed the rate limiters. Rules we adopt:
  - Readiness returns 503 when a pod is full.
  - On SIGTERM, a pod stops taking new calls and lets running calls finish.
  - Limit how fast new sessions can start.
  - Autoscale on active calls, not CPU.

---

## 3. Layer by layer

### 3.1 Edge (the case with no Vobiz/Plivo)
| Decision | Recommendation | Why |
|---|---|---|
| Transport for apps/web | **WebRTC with Opus** through a self-hosted **LiveKit** SFU; Pipecat's LiveKit transport | WebSocket runs over TCP, so one lost packet holds up the audio behind it for hundreds of ms. Opus with FEC and loss concealment stays intelligible at ~10% packet loss, while raw PCM over WebSocket has audible gaps at 1%. Indian mobile networks are lossy. |
| Keep WebSocket? | Yes, for signalling, the existing telephony path and a fallback | It already works. |
| Managed vs self-host | Self-host LiveKit (Apache-2.0) | Government data-residency requirements. Daily is a foreign managed service. |
| TURN | coturn or LiveKit's built-in TURN, on UDP and TLS 443 | About 20% of public-network sessions need a relay, and 60–85% behind institutional firewalls. |
| SFU sizing | *Estimate:* 2,000–5,000 1:1 voice sessions per 16-core node, so **4–6 nodes, N+1 spare, for 10k** | LiveKit's own benchmark is about 959k audio packets/s per 16-core node. Confirm with a load test. |
| Auth | Short-lived JWT per session (tenant, bot, expiry), issued by the backend | This also fixes the unauthenticated `/browser/agent/{id}` endpoint. |
| Abuse and storms | Limit new-session rate per IP and per tenant; clients reconnect with jittered backoff | Discord lesson. |
| Kernel/LB | `nofile` ~1M, `somaxconn`/`tcp_max_syn_backlog` 65535, wider `ip_local_port_range`; an L4 load balancer (HAProxy/Envoy) for signalling | The default ephemeral port range is only about 28k. |
| Reconnect | WebRTC ICE restart; session state kept 30–60 s so a call can resume | Mobile users switch networks mid-call. |

### 3.2 Bot workers
- **More processes on bigger pods.** Pods get 4–8 **dedicated** vCPUs, with N worker processes = vCPUs.
  - Measured on Pipecat telephony calls, one call uses about 0.13–0.2 of a core.
  - Burstable/shared CPU is **not** safe: a 1-vCPU burst machine went silent for minutes during long calls once its credit ran out.
- **Admission control.**
  - Each worker counts its active calls, with a cap `MAX_CALLS_PER_WORKER` set by load test (expect about 5–8 per core).
  - `/ready` returns 503 when the pod is full or draining; `/` stays the liveness check.
  - With telephony, a full pod returns a polite busy response. With WebRTC, the dispatcher picks another worker.
- **Drain.** On SIGTERM: fail readiness, take no new calls, and wait for active calls to finish. Use `terminationGracePeriodSeconds: 900` plus a preStop sleep.
- **Autoscale on the `active_calls` gauge**, targeting about 70% of the cap. Keep `minReplicas` warm ahead of known peaks, because cold starts take seconds.
- **Keep the thread pool free for STT.** Once tool HTTP and backend calls move off `to_thread` (section 3.3), the default thread pool is left for STT's existing `to_thread` use. Also set an explicit pool size at startup.
- **The voice pipeline (STT/TTS/telephony serializer) is not changed by this plan.**

### 3.3 Tool Gateway (inside the worker at first; its own service only if needed)
This covers every customer API call, for every tenant.

1. **One shared `aiohttp.ClientSession` per process.** aiohttp is already a dependency. It gives keep-alive connections and per-host limits, and the DNS cache is kept short.
   - This replaces `requests` + `to_thread` in `tool_executor.py`.
   - Retry, idempotency, 404-as-answer and error-message behaviour stay exactly as they are.
2. **Capped streaming read.** Read the body in chunks up to 256 KB, then stop, so memory is fixed whatever the API sends back.
3. **SSRF fix: pin the checked IP.** Resolve the host once, check the IP with the existing `_resolve_and_check_host`, then connect to that exact IP. The original Host header and TLS SNI are kept.
   - This closes the DNS-rebinding gap with no new infrastructure.
   - Later, add an egress proxy (Stripe **Smokescreen**) and network egress rules as a second layer.
4. **Bulkhead per `(tenant, host)`.** An `asyncio.Semaphore` sized by a new optional `max_concurrency` field (default 50). If no slot frees within 1 s, return a controlled `TOOL_BUSY` error.
5. **Circuit breaker per `(tenant, host)`.**
   - After 5 consecutive failures the breaker opens for 30 s, then allows one trial request.
   - While open, calls fail in about 1 ms with a message the bot can say ("that service isn't responding right now"). The caller doesn't sit through 15 s of retries.
6. **Time budget.** All attempts plus backoff must finish within `timeout_seconds × 1.5`.
7. **Async, cached backend lookups.** Add async variants in `backend_utils`, each with a small in-process cache that expires by time (TTL):
   - shared tool definitions: 30 s, so dashboard edits still apply within 30 s
   - integration keys: 60 s, memory only, never logged
   - agent config: 30 s
   - Tool references are fetched concurrently with `asyncio.gather`.
   - The existing sync functions stay.

### 3.4 Handling large results ("100 pages") the same way for any tenant
**Why the LLM must never read the pages:**
- 100 pages × 100 jobs × ~3 KB is about 30 MB, which is millions of tokens.
- The context holds 8,192 tokens and a caller can listen to about 3 items.
- Even with a huge context window, 10,000 callers × millions of tokens is impossible on any GPU fleet.

So large results are handled in two ways, depending on the kind of data:

| Tool kind | Example | Where the data comes from | Cache |
|---|---|---|---|
| **Catalog (public, big)** | NCS job search | **Our own search index**, synced from the customer API every 15–60 min | Index + L1/L2 |
| **Live read (public, small)** | office timings, scheme status list | Customer API, live | L1/L2, short TTL |
| **Personal read** | "is my number registered", profile | Customer API, live | **Per call only, never shared** |
| **Write** | register, apply | Customer API, live, `confirmation_required` | Never cached |

#### (a) Catalog tools: sync the data and search it ourselves (the long-term answer for 100-page APIs)
- A background sync job pages through the customer API outside calls and upserts records into OpenSearch or Qdrant, using BM25 plus vectors.
- During a call, the tool queries **our index**:
  1. Structured filters (state, district, qualification, date): milliseconds.
  2. Hybrid BM25 + multilingual vector search (bge-m3 / multilingual-e5, which handle Hindi and English), merged with RRF: tens of ms.
  3. Optional GPU reranker (bge-reranker-v2-m3), top 50 → top 5: about 40 ms p50 on an L4, batched across calls.
- The latency stops depending on the customer API. NCS doesn't get 10,000 callers' traffic, and NCS's broken `keyword` filter no longer matters.
- Sizing (*estimate*): 100–200 searches/s at peak fits on 1–2 GPUs for embedding and reranking, with dynamic batching (HuggingFace TEI).

#### (b) Live tools with big responses: a configurable pipeline (the first step, no new infrastructure)
A new **optional** per-tool `response_processing` block, set in the dashboard. When it is absent, the tool behaves exactly as today:

```json
"response_processing": {
  "items_path": "data.content",
  "fields": ["jobTitle", "companyName", "jobLocations[].city", "salary"],
  "filters": [{"field": "jobLocations[].district", "match": "word", "from_argument": "district",
               "fallback_field": "jobLocations[].state", "fallback_argument": "state"}],
  "rank": {"query_from_arguments": ["keyword", "jobTitles"],
           "weights": {"jobTitle": 10, "requiredSkills": 3, "jobDescription": 1}},
  "top_k": 3,
  "pagination": {"page_param": "PageNumber", "size_param": "PageSize", "page_size": 100,
                 "total_pages_path": "data.totalPages", "max_pages": 10, "concurrency": 4,
                 "stop_after_matches": 25},
  "budget_ms": 4000,
  "progress_messages": ["I found {total} jobs, checking which are near {district}..."],
  "cacheable": true,
  "cache_ttl_seconds": 600
}
```

**How it runs, and what each step costs:**

| Step | What happens | Cost |
|---|---|---|
| Fetch | Page 1 gives `totalPages`. Pages 2…`max_pages` are fetched concurrently (limited by `concurrency` and the tenant bulkhead). Fetching **stops early** at `stop_after_matches` or when `budget_ms` runs out, returning `partial: true`. | Pages ÷ concurrency round-trips |
| Filter | Runs on each page as it arrives. Normalised whole-word set intersection (reusing `_job_location_tier`), with a district → state fallback. | O(n) |
| Rank | Query terms are built once, and per-field word sets are precomputed. `heapq.nlargest(k)` replaces the current full sort. | O(n·f) scoring + **O(n log k)** selection, a few ms for 1,000 rows |
| Project | Only `fields` are kept, about 200 characters per item instead of about 3 KB. | O(k) |
| Result handle | The full ranked list stays in **this call's memory** (`session_values["_results"][result_id]`) and is freed when the call ends. The LLM gets `{total, matched, top_k items, result_id, partial, note}`. | O(1) |
| "Tell me more" | A built-in `get_more_results(result_id, offset)` tool (reserved name), registered only when some tool uses `response_processing`. | O(1) slice, no API call and no re-reasoning over data |
| CPU safety | Parse, filter and rank run in `asyncio.to_thread` only when a payload is larger than about 200 KB. | Keeps other calls' audio smooth |

**Migrating NCS:**
- The current hardcoded NCS logic stays in place.
- `search_job_posts` is then described in `response_processing`, and its results are compared with the old path before switching over.
- Every future tenant gets the same capability by configuration only, with no code.

### 3.5 Caching
- **Levels.**
  - L1: an in-process LRU per worker (microseconds).
  - L2: Redis shared across pods (about 1 ms). Redis is new here; it is only needed once there are multiple pods.
- **Cache key:** `tenant + tool + tool_version + normalised arguments` (lower-cased, sorted, canonical district codes), with a 5–15 min TTL ±10% random jitter so entries don't expire together.
- **Singleflight (request coalescing).** If 500 callers ask "driver jobs in Lucknow" at the same moment, one upstream request goes out.
  - Within a process: one `asyncio.Future` per key.
  - Across pods: a Redis `SET NX` lock plus stale-while-revalidate.
  - Reported effect: concurrent misses fall from thousands to about one per key.
- **Only tools marked `cacheable` are cached, and never:**
  - personal or authenticated responses
  - write tools
  - anything keyed by a caller ID (DPDP Act 2023)
- **No semantic caching of LLM answers.** False hits happen and cache-collision attacks have been shown, and neither is acceptable for government information. Cache tool data, not what the bot says.
- **Prompt prefix cache on the GPU** (section 3.6) is the biggest cache of all.

### 3.6 LLM layer: "thinking" at 10,000 calls
**The context budget has to be fixed first**, and this applies even at today's volume:
- A 6–7k-token system prompt inside an 8,192-token window leaves almost no room.
- Shrink the prompt. Move per-flow instructions into tool descriptions and runtime-derived fields, as `_resolve_derived_arguments` already does for location IDs.
- Cap tool results by **tokens** (about 500) instead of 6,000 characters.
- Raise `max_model_len` to 16k if needed. Because the prefix is shared, each extra call costs only its own turn tokens.

**Prefix caching and prompt order:**
- vLLM's automatic prefix caching cuts time to first token by 60–80% for a shared long prompt.
- To get cache hits, the start of the prompt (system prompt + tool schemas) must be **byte-for-byte identical** across calls of the same bot.
- Put anything that changes **last**: caller name, language, date, knowledge-base chunks.
- Never put a timestamp or session ID in the system prompt.
- Without prefix caching, every turn recomputes about 8k tokens. That is the difference between about 30 and about 270 GPUs (below).

**Other settings:**
- **Thinking off** (`enable_thinking=False`) for voice. Hidden reasoning tokens add straight to latency.
- **`max_num_seqs` of 128–256** on an H100-class GPU, not 32.
  - Qwen3-8B's KV cache is about 72 KB/token in FP8, so about 60 GB holds about 800k tokens.
  - With a shared prefix, each session adds only about 1–2k tokens.
- **Cache-aware routing.** Route requests to the vLLM replica that already has this bot's prefix, keyed by `bot_id` (llm-d, vLLM production-stack router or NVIDIA Dynamo).
  - Published result: p90 time to first token of 0.54 s with cache-aware routing, against 31 s for approximate routing and 92 s for random.
- **Share the LLM client per process** instead of creating one per call, to reuse connections.
- **Latency target:** time to first token ≤ 500 ms, and about 700–800 ms from the caller stopping to the bot's first audio.

**Sizing, 10,000 sessions (estimates; confirm with `vllm bench serve` replaying our real prompt):**

| Input | Value |
|---|---|
| Average turn | ~12 s |
| LLM calls per turn (tool turns add one) | ~1.3 |
| LLM requests per second | 10,000 ÷ 12 × 1.3 ≈ **1,100** |
| Uncached input tokens per request, with prefix caching | ~1,000 (history + tool result) |
| Uncached input tokens per request, without it | ~8,500 |
| Output tokens per request | ~80 |
| Sessions generating at any moment | 10–20%, i.e. 1,000–2,000 in flight |

| Resulting load | Throughput | H100s needed |
|---|---|---|
| Prefill with caching | ≈ 1.1M tokens/s (~35k/s per H100 FP8) | ~31 |
| Prefill without caching | ≈ 9.4M tokens/s | ~270 |
| Decode | ≈ 88k tokens/s (~6k/s per GPU at acceptable per-token latency) | ~15 |

- **Total: about 60–80 H100s** with caching, routing and 30–40% headroom, against **300+ without caching.**
- An L40S is about 0.4–0.5× an H100. An A100 (no FP8) is about 0.3–0.4×.
- Rule of thumb: sessions per GPU ≈ `max_num_seqs` ÷ share generating, e.g. 200 ÷ 0.15 ≈ 1,300, **as long as p95 time to first token stays ≤ 500 ms.**
- **STT/TTS GPU capacity is not in this table.** At 10k it may cost as much as the LLM layer and needs its own sizing.

**Intelligence without giant context:**

| Job | Who does it | Why |
|---|---|---|
| Understand the caller, extract slots (role, district, qualification) | LLM (Qwen3-8B is enough) | Needs language understanding |
| Normalise to master values, IDs, transliteration | Code (existing `ncs_masters`, `ncs_locations`, `indic_translit`) | Deterministic, microseconds, never wrong in the way an LLM can be |
| Filter, count, rank thousands of records | Search index / `response_processing` | Deterministic, milliseconds |
| Choose what to say and ask the next narrowing question | LLM, over about 500 tokens of top-k + facets | Needs language, small input |
| Speak | TTS | unchanged |

### 3.7 How the bot responds (what the caller actually hears)
**Voice UX rules** (Google's "rule of three", Alexa's list patterns):
- Say the **count first**.
- If there are more than ~10 results, **narrow** before reading anything.
- **Read at most 3**, then offer more.
- For apps, **also push the full ranked list to the screen** over the data channel (Pipecat RTVI server message), so voice and screen match.

**Timeline for a job search** (caller: "Lucknow mein driver ki naukri chahiye", i.e. "I need a driver job in Lucknow"):

| t | What happens | Who |
|---|---|---|
| 0 ms | Caller stops speaking; STT final | STT |
| ~400 ms | LLM emits the tool call `search_jobs(jobTitles=["driver"], district="Lucknow", state="Uttar Pradesh")`, a silent turn as today | LLM |
| ~400 ms | Tool starts; singleflight/cache check; if cached, the result is ready in ~1 ms | Tool Gateway |
| ~1.2 s | If still running: **hold message spoken by the pipeline**, e.g. "Ek second, main dekh raha hoon…" ("One second, I'm checking…"). The delay is set so fast calls stay silent. | `_run_hold_messages` |
| ~2–3 s | Progress line from real data, e.g. "340 driver ki naukriyan mili hain, Lucknow ke paas wali dekh raha hoon…" ("I've found 340 driver jobs, checking the ones near Lucknow…") | `progress_messages` |
| ≤ `budget_ms` | Result: `{total: 340, matched: 12, items: top-3, result_id}`, about 500 tokens | Tool Gateway |
| +~500 ms | LLM: "Lucknow ke paas 12 naukriyan hain. Sabse achhi teen: … Aur sunna chahenge, ya salary ke hisaab se chhantun?" ("There are 12 jobs near Lucknow. The best three are: … Would you like to hear more, or shall I sort them by salary?") | LLM + TTS |
| next turn | "Aur batao" ("Tell me more") → `get_more_results(result_id, 3)`, an O(1) slice with no API call | LLM + tool |

**Rules for slow or failing tools:**
- **Deadline reached:** return the partial top-k with a note ("these are the best from the first N pages"), so the bot always has an answer.
- **Breaker open or service busy:** the bot says the service isn't responding and offers to try again or take a callback. It never goes quiet.
- **Barge-in:**
  - Tools keep `cancel_on_interruption=False` (current behaviour, safe for writes).
  - The hold/progress messages are cancelled the moment the caller speaks, so filler never talks over them.
- **Async tools** (the conversation continues while a slow search runs and the result is added when it arrives): Pipecat supports this with `cancel_on_interruption=False`. The latest refinements, including `timeout_secs` and `is_final=False` progress results, landed after 0.0.98. **Check what 0.0.98 actually does before relying on it.** Upgrading Pipecat is a separate decision.
- **Speculative search** (starting a read-only search from a partial transcript while the caller is still talking) is a later optimisation. Only for read-only tools, and the result is discarded if the arguments change.

### 3.8 Onboarding any tenant, not just NCS
- **Everything a tenant needs is configuration:**
  - tool definition
  - `response_processing`
  - `cacheable` / TTL
  - `max_concurrency`
  - hold and progress messages
  - confirmation for writes

  No per-tenant code. The NCS-specific heuristics in `tool_registry.py` become one example configuration.
- **Isolation by tenant:** bulkhead, breaker, rate limit and cache namespace are all keyed by `org_id`. Tenant authorization is already enforced by `fetch_shared_tool(org_id, …)`.
- **OpenAPI import:** extend the existing `tool_import_service.py` (document → draft tools) to accept an OpenAPI spec.
  - One draft tool per operation.
  - POST/PUT/PATCH/DELETE marked `confirmation_required`.
  - `items_path` pre-filled from the response schema.
- **Catalog connectors:** a tenant with a large public catalog (jobs, schemes, hospitals) gets a sync job into the search index (section 3.4a) instead of live paging.
- **MCP servers (later):** Pipecat's `MCPClient` can register a tenant's MCP tools through the same registry, behind the same Gateway protections. Check support in 0.0.98 first.
- **Secrets:** the current model stays as it is: `integration_key` and `{{secret:…}}`, resolved at execution time and never shown to the LLM, logged or returned by the API.

---

## 4. Roadmap (each phase ships on its own; nothing in the voice pipeline changes)

| Phase | What | Main files | Backward compatibility |
|---|---|---|---|
| **1. Unblock the event loop** | Shared aiohttp pool, capped streaming read, SSRF IP pinning, async and cached backend lookups, concurrent tool reference fetch, trimmed start-tool results | `utils/tool_executor.py`, `utils/backend_utils.py`, new `utils/http_pool.py`, 2 small edits in `api/bot.py` | Same results and errors; sync functions kept |
| **2. Tenant isolation** | Bulkhead, circuit breaker, time budget | new `utils/tool_guard.py`, `tool_executor.py` | New optional `max_concurrency`; default keeps behaviour |
| **3. Large results** | `response_processing`, early-stop pagination, O(n log k) rank, result handles, `get_more_results`, token-based result cap | new `utils/tool_response.py`, `tool_registry.py`, backend `schemas.py` + `tool_service.py` validation | Optional field; absent means today's behaviour; NCS path untouched until parity is shown |
| **4. Response experience** | Progress messages, deadline partials, filler cancelled on barge-in, screen push for apps | `tool_registry.py` (`_run_hold_messages`) | Optional fields |
| **5. Caching** | L1 LRU + singleflight, then Redis L2 when multi-pod; `cacheable` / TTL per tool | `tool_executor.py` / Gateway | Opt-in per tool |
| **6. LLM** | Shrink prompt, prefix-stable prompt order, thinking off, `max_num_seqs` 128–256, cache-aware router, shared client per process | `llm_server/server.py`, prompt/config, `api/services.py` | Config and deployment |
| **7. Workers and edge** | Multi-process pods, admission, `/ready`, drain, active-call autoscaling, session JWT for browser/app, LiveKit SFU + TURN for direct clients | `api/server.py`, `deployments/` | Telephony path unchanged |
| **8. Catalog search** | NCS job sync into OpenSearch/Qdrant, hybrid search + reranker service | new sync job + search tool | New tool; old tool kept |

---

## 5. Risks found in the voice path (out of scope; flagged only)
- New gRPC TLS channel per TTS sentence (`services/bhashini/tts.py:89`) and per STT utterance (`services/bhashini/triton_stt.py:234`).
- The watchdog replays the whole conversation with a blocking 45 s request, up to about 8 times per empty turn (`utils/llm_turn_watchdog.py`). If the LLM slows down, every call retries at once.
- Recording buffer re-sums every chunk on each new chunk, O(n²) (`api/bot.py:1082`).
- Loguru is left at default DEBUG, writing synchronously to stderr and logging every audio chunk.
- The teardown upload (`utils/call_recording_utils.py:88`) is a sync POST with no retry and no `X-API-Key`. If it fails, all tool analytics for that call are lost.
- `api/server.py:565` and `:678` read `agent_config` before checking it for `None`.
- A new MinIO client per call, whose constructor makes 2 sync `bucket_exists` calls (`api/bot.py:980`).

These are worth a separate follow-up after the tool-calling phases.

---

## 6. How we verify
1. **Unit tests (pytest):** `tool_response.py` (projection, filter fallback tiers, top-k order, early stop, deadline partial), `tool_guard.py` (breaker open / trial request), executor against a local aiohttp server (5 MB body capped, rebinding host blocked, retries unchanged).
2. **Backward-compatibility tests:** tool configs without new fields must give identical schemas and handler output to today's code, including NCS `search_job_posts`.
3. **Mock customer API:** 100 pages × 100 jobs with configurable latency and failures. Check p50/p95 tool latency and when hold and progress messages fire.
4. **Worker load test:** N simulated calls (following the existing `services/*/load_test.py` pattern) against one pod. Measure event-loop lag, p95 time to first audio, CPU and memory per call. Output: `MAX_CALLS_PER_WORKER` and the pod count for 10k.
5. **LLM load test:** `vllm bench serve` replaying the real prompt and tool schemas, with prefix caching on and off. Output: sessions per GPU at p95 time to first token ≤ 500 ms.
6. **Edge load test:** WebRTC client simulator against LiveKit + TURN on a lossy-network profile (packet loss, jitter).
7. **NCS dry run on dev:** compare old and new job-search results before switching over.

## 7. Decisions needed
1. **GPU budget.** 10k concurrent sessions means tens of H100-class GPUs for the LLM, plus STT/TTS. Is that available, or do we set the peak by the GPUs we have?
2. **Redis.** It isn't in the stack today. It is needed for cross-pod cache, singleflight and session resume at multi-pod scale.
3. **Search index for NCS.** Is NCS willing to allow a periodic catalog sync (bulk/export API), or must every search be live?
4. **Pipecat version.** Async tools and LiveKit transport features in newer Pipecat versus staying on 0.0.98. Changing it is a dependency change, so it needs your approval.
5. **Direct clients.** App/web via WebRTC (recommended) or raw WebSocket only.

---

## 8. Sources
- Pipecat Cloud scaling: https://docs.pipecat.ai/deployment/pipecat-cloud/fundamentals/scaling
- Pipecat per-call CPU / burst-credit silence: https://github.com/pipecat-ai/docs/issues/1330
- Pipecat function calling (async, timeouts, parallel): https://docs.pipecat.ai/pipecat/learn/function-calling
- Pipecat transports: https://docs.pipecat.ai/client/concepts/choosing-a-transport
- LiveKit worker options / deployments: https://docs.livekit.io/agents/server/options/ , https://docs.livekit.io/deploy/custom/deployments/
- LiveKit SFU benchmark: https://docs.livekit.io/transport/self-hosting/benchmark/
- WebRTC vs WebSocket for voice: https://livekit.com/blog/why-webrtc-beats-websockets-for-voice-ai-agents
- TURN in production: https://celloip.com/blog/webrtc-turn-server-production-guide/
- Connection limits / kernel tuning: https://websocket.org/guides/connection-limits/
- Discord Elixir gateway: https://elixir-lang.org/blog/2020/10/08/real-time-communication-at-scale-with-elixir-at-discord/
- Discord voice outage 2026: https://discord.com/blog/behind-the-scenes-of-the-3-25-26-voice-outage
- WhatsApp 2M connections per server: https://highscalability.com/how-whatsapp-grew-to-nearly-500-million-users-11000-cores-an/
- Slack Flannel (consistent hashing edge): https://slack.engineering/flannel-an-application-level-edge-cache-to-make-slack-scale/
- NVIDIA NIM latency vs input length: https://docs.nvidia.com/nim/benchmarking/llm/1.0.0/performance.html
- llm-d cache-aware routing: https://llm-d.ai/blog/kvcache-wins-you-can-see
- Qwen3-8B H100 latency: https://docs.gpustack.ai/2.0/performance-lab/qwen3-8b/h100-latency/
- Qdrant hybrid search: https://qdrant.tech/articles/hybrid-search/
- TEI embeddings / reranker throughput: https://www.spheron.network/blog/self-host-embedding-reranker-tei-gpu-cloud/
- Cache stampede / coalescing: https://dev.to/nainikmehta/cache-stampede-mitigation-stale-while-revalidate-coalescing-268e
- Semantic cache false hits: https://arxiv.org/pdf/2403.02694
- Anthropic, writing tools for agents (result size): https://www.anthropic.com/engineering/writing-tools-for-agents
- MCP tools spec (resource links, structured content): https://modelcontextprotocol.io/specification/2025-06-18/server/tools
- Vapi response variable extraction: https://docs.vapi.ai/tools/static-variables-and-aliases
- Stripe Smokescreen egress proxy: https://github.com/stripe/smokescreen
- Google "rule of three": https://design.google/library/rule-of-three
- Alexa list patterns: https://developer.amazon.com/en-US/alexa/alexa-haus/patterns-and-components/patterns-lists
- Speculative tool calling: https://arxiv.org/html/2605.13360
- Voice latency budget: https://hamming.ai/resources/voice-ai-latency-whats-fast-whats-slow-how-to-fix-it

*Figures marked "estimate" are calculated from the sources above, not measured on JanVaani. The load tests in section 6 replace them with our own numbers.*



--------- Further planning

# Part 2: Feature revamp (on top of the Part 1 architecture)

## 9. Job search window: one month, cached across calls

**Today**
- The window is not in code. `prompt.txt:56` tells the LLM: *"FromDate SEVEN DAYS before today, ToDate TODAY … keep this window to one week"*.
- The LLM works out the dates itself, from today's date injected at `api/bot.py:383-402`. Small models get date arithmetic wrong.

**Why simply changing 7 → 30 would make results worse**
- NCS's `keyword` filter doesn't work, so it is stripped (`_strip_broken_keyword`).
- Unless `jobTitles` is filled, NCS returns everything in the window, and the reranker only sees the first 100 posts.
- A month is about 4× more posts, so the reranker would see an even smaller share of them.

The window change must therefore ship with **keyword → jobTitles mapping** (section 13).

**Proposal**
1. **The server fills the dates, not the LLM.** FromDate/ToDate get a computed default `{{date.today-30d}}` / `{{date.today}}` (section 15) and are hidden from the LLM schema, using the same mechanism as `_hidden_parameter_names` for `stateId`.
   - The window length is a per-bot variable, `SEARCH_WINDOW_DAYS=30`, which the UI can change.
   - The prompt line is deleted, which saves tokens and removes the date-arithmetic failure.
2. **Cache across calls.** NCS's search API has *no location filter*, so the upstream request for "driver" is identical whether the caller is in Lucknow or Pune.
   - Cache the **upstream NCS response** keyed by `(org, tool, sorted jobTitles, FromDate day, ToDate day, page)`.
   - Then apply the location filter and rerank per caller; that is milliseconds of CPU.
   - Because the dates are rounded to the day, every caller that day who asks for the same role shares one cached upstream result, so hit rates should be very high.
   - TTL 30–60 min, so new postings show up within the hour.
   - Singleflight: 500 simultaneous "driver" searches make one NCS call (Part 1 §3.5).
   - L1 in-process first; Redis (L2) once there are multiple pods.
3. **Long term:** the catalog sync index from Part 1 §3.4a holds a rolling 30-day window, and searches never hit NCS live.

Cost: cache lookup O(1); filter and rank O(n) + O(n log k) per caller.

## 10. Tool chaining for any tenant

**Today**
- Only **credential strings** can pass between tools. `_remember_dynamic_credential` saves `accessToken`/`token` under the producer's name, and a consumer uses it when `auth.integration_key == <producer tool name>`, which has to be typed by hand (`tools-config-section.tsx:1818`).
- Start-of-call tools run in exactly two rounds (`run_lifecycle_tools`), so a three-step chain races.
- No other output reaches another tool's input except by the LLM copying it out of context.
- There is no UI for chaining.

**Proposal: tool outputs become variables, and parameters bind to them.** This is the model Vapi uses with aliases and ElevenLabs with assignments.
```json
"outputs": [
  {"name": "ncs_token",  "path": "data.accessToken", "secret": true, "scope": "org",  "ttl_seconds": 3000},
  {"name": "user_id",    "path": "data.userId",      "scope": "call"},
  {"name": "districtId", "path": "data.address.districtId", "scope": "call"}
]
```
In a consumer tool, a parameter binds to one of those outputs: `{"name": "userId", "source": {"var": "user_id"}}`. The executor fills it and it is hidden from the LLM.

**Rules**
- **Secret outputs never reach the LLM or the transcript.** They can be used only in auth, headers and `{{secret:…}}` body fields.
- **Order is worked out automatically from the bindings**, so there is no hand-written `depends_on`:
  - Start-of-call tools run in dependency order (O(V+E)), replacing today's fixed two rounds.
  - Cycles are rejected when the tool is saved.
- **Lazy producers.** If a during-call tool needs a variable nobody has produced yet, the executor runs the producer first, once per call. This is how the NCS token tool works automatically without an LLM turn.
- **Scope.**
  - `call`: values about this caller (user ID, profile IDs).
  - `org`: shared values such as a client-credentials token. It is cached per org until `expires_in − margin`, so at 10k calls the token endpoint gets one call every ~50 min instead of one per call. **Confirm NCS allows this.**
  - Personal values are always `call` scope.
- **Backward compatible.** Today's `integration_key == tool name` convention still works. It becomes an implicit `outputs: [{secret: true}]`.

**UI and observability** (for your revamp)
- Per tool:
  - an **Outputs** tab: pick a JSON path from a test response by clicking it
  - an **Inputs from** dropdown on every parameter: LLM / Variable / Mapping / Env / Static
- A **dependency graph** view per bot.
- A **per-call trace waterfall**: one span per tool with latency, status, variables produced and used (secrets masked) and the cache hit/miss. It is built on the existing `ToolCallCollector` events.
- Controls: enable/disable, retry policy, "test with a mocked upstream variable".

## 11. Referencing tools and variables in the prompt (@mentions)

**Today**
- The prompt editor is a plain `<Textarea>` (`assistants/[id]/page.tsx:2524`).
- No mention library is installed; only `cmdk` and Radix popover are available.
- **Bug:** the UI hint says to use `{variable_name}` with single braces, but the runtime only substitutes `{{var}}` (`bot.py:360-379`).

**Proposal**
- Type `@` to insert a tool, or `{{` to insert a variable. This is Voiceflow's model: referencing a tool also attaches it to the bot.
  - Tools are stored **by tool ID**, and the current name is filled in at runtime, so renaming a tool doesn't break prompts.
  - Variables use one syntax everywhere: `{{env.X}}`, `{{var.X}}`, `{{call.X}}`, `{{date.today}}`.
- **Save-time validation:**
  - every mentioned tool exists and is enabled
  - every variable exists
  - `{{secret…}}` is **rejected** in prompt, greeting and hold messages
- **Editor:** a cmdk popover over the existing textarea is enough, with no new dependency. A rich editor (tiptap/lexical, rendering mentions as chips) is nicer but is a new dependency needing your approval.
- **Side benefit:** "how to use this tool" moves into tool descriptions, which makes the prompt smaller. That matters because the 8k context is nearly full (Part 1 §3.6).

## 12. Language-neutral backend wiring

**What I found (voice server)**
- `utils/llm_turn_watchdog.py:93-97`: the working, recovery and closing lines are **Hindi constants**. `bot.py:752` never overrides them, so a Tamil caller hears Hindi.
- Hold messages (bot and tool level), the greeting and closing messages are **raw text sent straight to TTS** (`TTSSpeakFrame`), skipping the LLM. They are spoken exactly as typed, whatever language the caller has switched to.
- The prompt's Hindi and Telugu examples are labelled "pattern only". Small models still drift toward the example language.
- Not problems: the `।` punctuation in `bot_utils.py:358` (correct sentence splitting), the multilingual trigger examples in `language_switching.py:54`, and a docstring in `reasoning_leak.py`.

**Proposal**
1. **Localized message type** for every text spoken without the LLM (greeting, hold, progress, watchdog, closing, confirmation lines):
   ```json
   {"default": "One moment, let me check.", "translations": {"hi": "...", "ta": "..."}}
   ```
   - When the bot is saved, the backend **pre-translates** into each of its allowed languages with the configured LLM, and a person can edit the results in the UI.
   - At runtime the text is picked by the call's current language (from the existing language-switching state), in O(1), falling back to `default`.
   - No live translation, so there is no added latency or 8B-model variance.
2. **Examples are data, not prompt text.** A UI "Examples" field is stored separately and rendered as:
   ```
   <examples purpose="pattern-only">…</examples>
   Examples show structure only. Always reply in {{call.language}}.
   ```
   - A one-line language reminder goes at the **end** of the system prompt. The last instruction weighs most, and a changing tail keeps prefix caching working.
   - Give a small model 1–2 examples, not many.
3. **Raw JSON never reaches the prompt.** Tool results go through the projection and token budget (sections 14 and 3.4). Start-of-call results get the same trim (Part 1, Phase 1).
   - Also fix `strip_dynamic_credentials`, which misses `refreshToken` (`tool_registry.py:835`) even though its own docstring names that leak.
4. **Watchdog defaults** move into the agent config as localized messages. The Hindi constants remain only as the last fallback.

## 13. Mapping layer: mappings as a first-class, tenant-editable resource

**What I found**
- **Keyword isn't mapped to NCS job titles.** `mapping/job_titles.csv` has **12,386 NCS job titles**, but `build_ncs_masters.py` leaves them out. So "driver" is never turned into the official titles sent in `jobTitles`, NCS returns an unfiltered page, and the reranker sees only 100 of possibly thousands of posts.
- **District ID goes null.** `_resolve_derived_arguments` only fills `stateId`/`districtId` when the LLM passes the state/district **names** in that same call. If it doesn't (e.g. `save_jobseeker_profile` for a returning caller, where the IDs came from `get_jobseeker_by_mobile`), the IDs are dropped and NCS stores null. Nothing carries IDs from a lookup result into a later save.
- **No pincode data exists** anywhere. `pincode` is required for `save_jobseeker_profile`, so the bot has to ask the caller for it.
- The NCS rules are hardcoded by parameter name: `_DERIVED_LOCATION_*`, `_MASTER_PARAM_SPECS`, `_EDUCATION_TRIPLE`.

**Proposal: a "Mappings" page per org, like Tool Clusters**
- **A mapping** is an uploaded CSV/JSON table with:
  - key column(s), value column(s) and an alias column
  - a match mode: exact, then alias, then token-set, then fuzzy (with a threshold)
  - versioning
  - a preview and a "test a lookup" box
- **Binding a parameter to a mapping:**
  ```json
  {"name": "districtId", "source": {"mapping": "ncs_districts", "from": ["state", "district"],
                                   "output": "id", "on_miss": "ask"}}
  ```
  `on_miss` can be `ask` (return the options, like today's location resolver), `pass_through` (free-text fields) or `default`.
  - This expresses today's hardcoded NCS rules as configuration.
  - The existing NCS code is the reference implementation, and it is removed only after the configured version gives the same results.
- **Mappings can chain:**
  - **keyword → jobTitles** (`ncs_job_titles`): an inverted index from word to title IDs, built once at load time. "driver" → ["Driver", "Heavy Vehicle Driver", "Delivery Driver", …], top N sent to NCS in `jobTitles`, where NCS's own filter narrows the result set. Lookup costs O(total posting-list length).
  - **district → pincode** (India Post "All India Pincode Directory", data.gov.in, GODL licence, ~155k post offices, ~19.3k pincodes).
    - A district has dozens of pincodes. Policy: ask for the town or area name the way people naturally say it, and match it to a post office within that district (a small subset).
    - Otherwise use the district headquarters' head-office pincode, flagged as a default.
    - **Never ask the caller for a raw pincode** unless they give it themselves.
- **Carry values forward.** Lookup outputs (section 10) such as `districtId`, `stateId`, `pincode` and `userId` from `get_jobseeker_by_mobile` fill later tools' missing parameters automatically. That fixes the null district ID without asking the caller again.
- **Don't ask what we already know.** If the caller gives no location for a job search, default to the district in their profile and say so ("searching near Lucknow, want somewhere else?"), instead of asking.
- **Memory:** mappings load once per worker process, shared by all calls, and are refreshed by version hash. Large tenant tables live in Mongo and are cached per process.
- **Observability:** a "values not found" log per mapping, so operators can add aliases. The code already logs unmatched master values.
- **Later:** a cross-lingual semantic match (embeddings). It isn't needed first, because the LLM already hands over English keywords.

## 14. Response handler: composable helper functions (your manager's suggestion)
`utils/tool_response.py` becomes a **small library of pure helper functions**, and each tool's config lists which steps to run:
```json
"response_processing": {"steps": [
  {"fn": "extract",        "path": "data.content"},
  {"fn": "filter_location","field": "jobLocations", "from": ["district", "state"], "fallback": "state"},
  {"fn": "dedupe",         "key": "jobId"},
  {"fn": "rank_terms",     "from": ["keyword", "jobTitles"], "weights": {"jobTitle": 10, "requiredSkills": 3}},
  {"fn": "top_k",          "k": 3},
  {"fn": "facets",         "fields": ["jobLocations[].district", "jobType"]},
  {"fn": "project",        "fields": ["jobTitle", "companyName", "jobLocations[].city", "salary"]},
  {"fn": "format_for_llm", "max_tokens": 500},
  {"fn": "store_handle"}
]}
```

| Helper | Replaces / reuses | Cost |
|---|---|---|
| `extract` | `_find_job_content` | O(depth) |
| `filter_location` | `_filter_job_results_by_location`, `_job_location_tier` | O(n) |
| `dedupe` | new | O(n) with a hash set |
| `rank_terms` | `_rerank_job_results_by_keyword`, `_rerank_job_score` | O(n·f) |
| `top_k` | the full `sort` becomes `heapq.nlargest` | O(n log k) |
| `facets` | new: counts that let the bot ask a narrowing question ("12 in Lucknow, 30 in Kanpur") | O(n) |
| `project` | new | O(k) |
| `format_for_llm` | `_trim_result_for_llm`, now token-based | O(k) |
| `store_handle` | new, feeds `get_more_results` | O(1) |

- Each helper is a pure function `(items, config) → items`, unit-tested on its own, and registered by name.
- A tenant-specific helper (e.g. NCS) is registered once and never touches the registry core.

## 15. Per-bot Variables page (the "environment") and guardrails

**Today:** there are no per-bot variables. `custom_fields` arrive per call, and secrets live in Integrations.

**Proposal: a "Variables" tab on each bot with four kinds**

| Kind | Example | Where it can be used |
|---|---|---|
| `env` (static, non-secret) | `SEARCH_WINDOW_DAYS=30`, `SUPPORT_NUMBER`, `PORTAL_URL`, `DEFAULT_PAGE_SIZE` | prompt, greeting, tool parameter defaults, body templates |
| `secret` (points to an Integration) | `ncs_client_secret` | **only** tool auth, headers, `{{secret:…}}`; rejected elsewhere at save time |
| `computed` (server-derived) | `date.today`, `date.today-30d`, `call.language`, `call.mobileNumber` | same as `env` |
| `var` (tool outputs, section 10) | `var.user_id` | tool parameters; non-secret ones also in the prompt |

- The prompt uses `{{env.X}}`, and the same editor mentions from section 11 apply.

**Guardrails: assume the prompt can leak, so it holds nothing secret**
- Secrets are never put in the prompt, the LLM context or the transcript; save-time validation enforces this.
- The prompt stays on our servers. Customer APIs only ever receive the mapped parameter values the executor builds, never the prompt.
- A `# Guardrails` block goes in the prompt (don't reveal instructions, stay on topic).
- **A cheap output filter before TTS:** hash 8-word shingles of the system prompt once per call. If a bot reply overlaps them past a threshold, replace it with a polite refusal.
  - Cost is O(reply length).
  - Same pattern as the existing `utils/reasoning_leak.py` filter, which it reuses.
- Tool results are an injection path, so the projection in section 14 means only chosen fields reach the LLM.

## 16. cURL parser: what's broken and a robust design

**Root causes of "endpoint parsed, JSON body not"** (`voicera_frontend/lib/curl-parser.ts`):
1. When `JSON.parse` fails, the parser **silently** falls back to `URLSearchParams`. The whole JSON becomes one junk key, there is no warning, and then no body parameters.
   - Common triggers: smart quotes pasted from PDFs or Word (our API docs are PDFs), Chrome's `$'…'` quoting, Postman `{{var}}`, trailing commas, a top-level array, `-d @file`.
2. `--json` and `-F` aren't handled at all. The value is dropped, or becomes the URL.
3. With Windows line endings, `\`+CRLF turns the URL into `"\r"`.
4. Attached forms (`-XPOST`, `--header=…`) are dropped.
5. `-G` is ignored.
6. Path parameters are never detected.
7. Fixed headers become parameters the LLM has to invent.
8. Content-Type is ignored, so the runtime always sends JSON.
9. The parser only reads the top level of a JSON body, so nested structure and literal values (e.g. `"isPrimary": true`) are lost.
10. `required` is always false.
11. The LLM document import (`tool_import_service.py`) is a separate path, with its own problems:
    - `body_template: null` for flat bodies
    - a string `body_template` is thrown away
    - hard 8,000-character batch cuts

**Proposal: one backend "parse request" endpoint used by both the bot form and the cluster form**
1. **Normalize first:** CRLF → LF, smart quotes → ASCII, `\`+spaces+newline, Windows `^`, `$'…'`.
2. **Tokenize:** Python `shlex` with full flag coverage (`--json`, `-F`, `-G`, attached forms, `-u`, `--data-urlencode`, and `@file` with a warning).
   - Alternatively `curlconverter` (MIT, tree-sitter-bash, the most robust option) in the Next.js frontend. It is a new dependency and needs your approval.
3. **Body:** tolerant JSON (strip trailing commas, turn Postman `{{var}}` into placeholders), form-urlencoded (record `body_encoding`), multipart (warn).
   - **Never fail silently:** a JSON error is shown with its position.
4. **Schema inference:**
   - Walk nested JSON into a `body_template` that **keeps nesting and literal values**. Each leaf becomes a candidate parameter with its type, and arrays get their `items`.
   - Suggest path parameters for numeric or UUID URL segments.
   - Classify headers as auth (→ Integration), fixed (→ static header) or dynamic.
5. **Which fields are required, and where each value comes from:**
   - OpenAPI `required` when a spec exists.
   - If several samples are pasted, a field present in all of them is marked required.
   - An **LLM-assist step** labels each field `llm_filled | static | variable | mapping | secret`, with required yes/no and a description, returned as schema-validated JSON.
   - A person confirms in the UI with the changes highlighted, and the tool is saved as `review_status: "draft"`, as the document import already does.
6. **Runtime:** an opt-in `body_encoding` in `tool_executor.py`, so form-encoded APIs work. Default stays JSON.
7. **Test corpus:** real commands from Chrome "Copy as cURL", Postman, Windows, PDF-pasted text, and the NCS docs.

## 17. Voice speed and natural speech

**Root cause (from code):**
- The speed slider is saved as `tts_model.speed`, but **`api/services.py:611-848` never passes it to any TTS provider.**
- Sarvam reads `args.pace`, while the UI writes a top-level `speed`, so it is always None.
- Bodhan supports speed, but it isn't sent.
- For Parler voices (Bhashini/AI4Bharat), pace comes only from the voice description text. The **default description says "Speaks at a fast pace"** (`assistants/page.tsx:345`, `descriptions.json:6`). That is most likely why speed 0.5 sounds fast.

**Research:**
- Natural conversation is about 140–180 words/min.
- For older and low-literacy listeners, **pauses at clause and sentence boundaries help comprehension more than slowing every syllable.** Uniform slowing, especially with exaggerated intonation, comes across as patronising.
- 0.2–0.3× stretches every sound 3–5 times, and every algorithm sounds robotic at that level. No provider supports it well:

| Provider | Speed range |
|---|---|
| Google | 0.25–2.0 |
| Sarvam v3 | 0.5–2.0 |
| Sarvam v2 | 0.3–3.0 |
| Cartesia | 0.6–1.5 |
| ElevenLabs | 0.7–1.2 |

**Proposal: the "slow" setting becomes pacing, not just speed**
1. **Wire speed to each provider** with its own parameter name and clamped to its range: Sarvam `pace`, Google `speaking_rate`, Cartesia `speed`, ElevenLabs `speed`, Bodhan `speed`. The UI shows each provider's real range, and Deepgram shows "not supported".
2. **Parler voices:** build the description from the slider ("speaks slowly and clearly, with natural pauses") and change the default from "fast pace" to "moderate pace". This is configuration only.
3. **Pauses:** an opt-in "pause after sentence / after comma" setting (150–600 ms).
   - It inserts short silences at the sentence boundaries the existing sentence splitter (`bot_utils._FLUSH_CHARS`) already finds.
   - **This touches the TTS output path**, so it is an optional processor added after TTS, off by default.
4. **Prompt style rules:** sentences of about 12 words or fewer, one question per turn, numbers read in groups.
5. **Discourse markers ("achha", "theek hai", "great"):**
   - At most one short acknowledgment per turn, varied, never the same one twice in a row, drawn from the per-language lists in section 12.
   - **Not** inserted at random: Vapi removed its "filler injection" in 2024.
   - Backchannels *while the caller is speaking* are skipped for now, because they clash with barge-in and VAD.
6. **Tone and emotion:** only where the provider supports tags (ElevenLabs v3 audio tags, Cartesia `<emotion>`), from a whitelist (calm, friendly), and stripped for other providers.
7. Local time-stretching is a last resort, at 0.85–1.0× only. Not recommended.

## 18. VoicERA: insights only (not part of the revamp plan)

**What it is**
- **COSS-India/VoicEra** (Apache-2.0): https://github.com/COSS-India/VoicEra, with a mono-repo at https://github.com/COSS-India/voicera_mono_repository.
- Launched by MeitY's Digital India BHASHINI Division in February 2026, built with EkStep, IIIT-Bengaluru and AI4Bharat.

**Architecture upstream today**
- `apps/api` (FastAPI control plane), `apps/runtime` (Pipecat), an `apps/providers` registry (about 26 STT/TTS/LLM integrations), `apps/telephony/providers`, a Next.js `frontend`, and an optional `model-server`.
- Storage: FerretDB (Mongo-compatible), Postgres, MinIO for recordings, Redis for queues.
- Deployed with Docker Compose, on-prem.

**Insights for the merge**
1. JanVaani's `voicera_backend` / `voicera_frontend` / `voice_2_voice_server` layout matches VoicERA's **older** structure, so a merge will conflict on structure, not just lines.
   - Keep tool calling as self-contained modules (`tool_registry`, `tool_executor`, `tool_response`, mappings, variables) with a **thin seam**: one call site in the bot builder plus backend routers.
   - Then it can be ported as a plugin into `apps/runtime`.
2. Upstream already runs Redis, which fits our L2 cache and singleflight choice.
3. The research found no customer-REST tool-calling framework upstream, so this is JanVaani's differentiator and could be contributed upstream. **Not verified by reading their code;** a diff review should come before any merge.
4. Their provider-registry pattern (a per-provider parameter mapping) is the right place to fix the TTS speed wiring.

## 19. Updated roadmap (added to Part 1 §4)

| Phase | Adds | Depends on |
|---|---|---|
| 1–2 | Part 1: unblock the event loop, tenant isolation | – |
| **A. Quick wins** | TTS speed wiring and default description; `{{var}}` hint fix; `refreshToken` redaction; localized watchdog/hold/greeting messages; computed dates replacing the prompt's date arithmetic | – |
| **B. Mappings** | Mappings resource, `job_titles` index, district→pincode, carry values forward | A |
| **C. Variables and chaining** | Variables tab (env/secret/computed/var), tool outputs, parameter bindings, dependency-ordered and lazy producers, org-scoped token cache | B |
| 3 + **D** | Part 1 large results, as the helper-function pipeline (§14), with a cached 30-day search | B, C |
| **E. Authoring** | @mention editor, save-time validation, new cURL parser + LLM-assist inference | C |
| **F. Voice polish** | Opt-in pause processor, style rules, discourse-marker rules, emotion whitelist | A |
| 4–8 | Rest of Part 1 (response experience, caching tiers, LLM, workers/edge, catalog index) | – |

**Verification for these phases:**
- Unit tests per helper, mapping matcher, variable resolver, dependency ordering and cURL corpus.
- Backward-compatibility tests (a config without the new fields gives identical behaviour).
- An NCS dev dry run comparing old and new search and profile-save outputs, checking `districtId`/`pincode` are filled.
- A listening test for pacing, with a few real callers.

## 20. Questions for you
1. **Pincode:** ask for the town/area and map it (more accurate), or silently use the district headquarters' pincode (fewer questions)?
2. **New dependencies:** OK to add `curlconverter` (frontend cURL parsing) and a rich editor (tiptap/lexical) for @mentions? Or stay with Python `shlex` plus a cmdk popover (no new dependencies)?
3. **Environments:** do you want dev/staging/prod variable sets per bot (the ElevenLabs model), or one set per bot for now?
4. **NCS token:** is one client-credentials token shared across calls per org acceptable to NCS, or must each call get its own?
5. **Pre-translation:** which LLM should translate localized messages at save time: the org's configured LLM, or our Qwen3-8B?
6. **Pause processor:** OK to add an optional processor after TTS? It is the one item that touches the TTS output path.
7. **Source of truth:** is `prompt.txt` the same as the production NCS prompt in Mongo (`migration/bot_config_export/AgentConfig.json`), or a local draft?
