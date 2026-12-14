# Tool-calling reliability: issues found, what was built, limits, and what is still needed

Scope of this document: one long working session (13 Oct 2026) on the eShram / NCS voice bot, covering the voice server (`voice_2_voice_server`), the backend (`voicera_backend`) and the dashboard (`voicera_frontend`).

Everything below was checked against real call logs, the Mongo tool-event history, and the live NCS API unless it says otherwise.

---

## 1. Summary

The bot kept failing at tool calls for one underlying reason: **it often had the information but the tool call did not carry it**, and the model (see section 6) could not be relied on to reason its way round that. The failures were not mainly NCS outages or bad credentials.

What we did, in order:

1. Analysed all stored eShram calls and found the failure patterns (section 2).
2. Built a **call-scoped facts store and a rule engine** that fills and derives tool arguments from what the call already knows (section 4.1–4.3).
3. Fixed the **open production bugs** that analysis surfaced (pincode lists, opaque errors, invented IDs).
4. Built a **Workspace**: temporary shared storage so a search can download *every* page of a big result, store it, and search it, instead of looking at the first 100 jobs (section 4.4).
5. Fixed a second round of problems found in live browser tests: **multi-place search, the profile-location default, made-up values, and the model announcing success after a failure** (section 4.5).
6. Verified live against the real NCS API, real MinIO and the real backend, with tests for every piece.

Two of the bugs we hit were introduced by our own changes during the session; they are listed honestly in section 3.

---

## 2. The problems we found

### 2.1 Evidence base

- 380 eShram calls and 1,585 tool executions between 22 Sep and 13 Oct (SmartPing, browser, and the `eShram-CC-Smart` consent bot).
- 163 of those calls used an action tool; **74 of them (45%) had at least one failed action-tool call**.
- Failures per tool (failed / total executions): `register_jobseeker` 78/104, `save_jobseeker_profile` 48/69, `create_job_post` 44/49, `get_job_details` 23/25 (consent bot, no `jobId`).

### 2.2 Failure classes

| # | Problem | Evidence | Root cause |
|---|---|---|---|
| 1 | `save_jobseeker_profile` sent with a pincode but no `stateId`/`districtId`; the model then invented `stateId: 10` (Uttar Pradesh is 9) | Call `90a58c01`: NCS 400 "districtId / stateId required", three identical retries, then the bot gave up | The live tool had no `state`/`district` parameters, so the local resolver never ran. Nothing derived a location from a pincode. The error text told the model to "fix the field yourself", which invites invented values |
| 2 | `register_jobseeker` retried 10 times with no district although the caller had said it | 62 `DISTRICT_MISSING` failures, 49 identical-argument retries | The model passed state only; there was no memory of what the caller said and no guard against repeating a refused call |
| 3 | `create_job_post` sent a **list of six pincodes** | 11 of 13 calls failed since 10 Oct with "Invalid request format" | The `pincode` parameter was bound to the India_pincode mapping with `mode: search, limit: 6` |
| 4 | Caller's profile data not reused | 13 `save_jobseeker_profile` failures for a missing date of birth or gender that the earlier lookup had returned | Hydration only existed for four hard-coded tool names |
| 5 | Placeholder values sent to the API | `degree: "Not specified"`, `userId: "..._placeholder"` | The model fills required fields it does not know |
| 6 | Opaque API errors | "Invalid request format", 403 "Client ID mismatch" | The model can only guess or loop on these |
| 7 | Job search looked at only the first 100 results | A search matching **25,756 posts over 258 pages** showed the model **0** jobs | NCS cannot filter by place, so the bot fetched one page and filtered that locally |
| 8 | Job search for several places not possible | Caller asked for Delhi, Pune and Bangalore; the model passed no place | The tool took one `state`/`district`; the runtime then defaulted to the caller's **profile home** (see 2.3) |
| 9 | Model reported success after a failed save | Browser call 13 Oct: the save was correctly refused, the model then said the location was "successfully updated" | Weak model ignoring `success: false` |
| 10 | The bot demanded education and skills for a location-only update | Browser call 13 Oct | The tool marked education/skills required and the prompt said "NCS requires these every time". NCS does not (section 5) |

### 2.3 The profile-location default

An older runtime feature fills a job search's state/district from the caller's NCS profile when no place is given. For a caller who lives in Noida and is searching for work in Pune, this silently searched Noida. Four searches in one call did exactly that.

### 2.4 Things we learned about the data

- The NCS jobseeker lookup returns only: `userId, fullName, mobileNumber, email, role, status, ncsPortalId, stateName, districtName`. **No gender, date of birth, education or pincode.** Earlier test users happened to have more.
- A huge share of NCS job posts are duplicates. One "Developer" search returned 20,560 rows that contained **23 distinct postings**; 5,452 of them were the same Monster India posting.
- NCS posts carry a city and sometimes a pincode, never a district. Cities are spelled the way employers type them ("Bangalore", "Noida").
- India Post (our pincode directory) spells many districts differently from NCS. Naive fuzzy matching silently gave wrong districts: Faizabad → Firozabad, Malegaon → Jalgaon, East Champaran → Pashchim Champaran, South Dinajpur → Uttar Dinajpur.
- About 8% of pincodes appear under more than one district in the raw directory (340 of 19,227, i.e. 1.7%, remain genuinely ambiguous after strict matching).

---

## 3. Regressions we introduced (and fixed)

These were found by live testing, not by the unit tests, so they are recorded here as a lesson:

1. **Search sent to the wrong place.** The new location rule treated a job *search* like a profile *save* and paired the new search state (Delhi) with the district remembered from an earlier statement (Patna). Result: 0 jobs. Fix: the rule now ignores search tools that only take place filters, and never mixes this call's state with a remembered district.
2. **Job title re-asked.** The new required-field check fired before existing code that derives `jobTitles` from the keyword. Fix: tools can mark parameters a later stage fills.
3. **Stale pincode reused for a different place.** A pincode remembered from a profile call was reused for a job post in another city. Fix: a pincode that came only from memory is re-derived when this call states a place it does not match.
4. **Shared dataset reuse never reported its end**, so its listing would have stayed "live" for two hours. Fix: reuse is recorded in the call's memory.
5. **Colloquial city names never matched** ("Bangalore" vs NCS "Bengaluru Urban"), so Bangalore returned 0. Fix: the existing alias table now counts as the district's own names, with a state check so Noida in Maharashtra does not match Gautam Buddha Nagar.
6. **A multi-location job read out as its first city only**, so a job matched to Bangalore read "Ahmedabad". Fix: up to three locations are shown.

---

## 4. What was built

### 4.1 Call facts (`voice_2_voice_server/utils/call_facts.py`)

- A per-call, in-memory store of everything the call learns, under each field's *own name* (no list of fields), matched ignoring case and punctuation (`pinCode` = `pincode`).
- Filled from: tool arguments the model passed, every field of every tool response, and `custom_fields`.
- Precedence: caller-stated > record/custom field > derived. A derived value never overwrites a stated one.
- Rejects placeholders ("Not specified", "N/A", `*_placeholder`), credentials, and over-large values.
- Injects a "What this call already knows" block into the model's context and refreshes it after each tool call.
- Only **required** parameters are auto-filled from facts. Optional ones (search filters, preferences) never are, so "jobs anywhere in India" is not turned into a search of the caller's home state.

### 4.2 Rule engine (`utils/field_resolver.py`)

Opt-in per bot via `agent_config.field_resolution`. Rules are **data**, so another organisation needs a mapping and a few lines of config, not code.

- `mapping_lookup`: given known fields, fill several outputs from one row of a tenant mapping; ambiguous matches are left alone.
- `builtin:ncs_location`: pincode ↔ state/district ↔ `stateId`/`districtId`, validated against the NCS master. Invented IDs are always replaced. A misheard or malformed pincode is turned into a question.
- `builtin:ncs_education`: a degree implies the qualification.
- **Pre-flight**: a missing required field gives the model a specific instruction listing what is already known; a list sent where one value belongs asks which; a required value the model *cannot* supply (hidden, never filled) says "action unavailable" instead of sending the model to ask the caller.
- **API error translation**: a 400 that names fields is explained per field; configurable hints replace opaque errors (for example 403).
- **Loop guard**: an identical call the API already refused is not sent again.
- **Placeholder values** per field (`dateOfBirth: 1990-01-01`, `gender: ANY`) count as missing.
- **"NOT DONE" marker** on every failed action's error.

### 4.3 Location data

- `utils/pincode_locations.py`: reverse pincode → NCS state/district from the live 155,599-row `India_pincode` mapping, plus district → pincode (narrowed by a named city), plus city → district.
- `utils/ncs_locations.py::resolve_strict` and `data/india_post_aliases.json`: exact / curated-alias / near-identical matching only. **99.4% of directory rows** map to an NCS district; anything else is dropped rather than guessed.
- `utils/mapping_index.py`: generic "find rows by any column" for the mapping rule.

### 4.4 Workspace (temporary shared storage for large tool responses)

**Behaviour**
- A tool result under 5 MB of raw download stays in the call's own memory. Over 5 MB it is stored in the **MinIO bucket `workspace`** as gzip JSONL (compact rows only), and registered in Mongo (`WorkspaceDatasets`, `WorkspaceCalls`).
- The search downloads **every page** concurrently (default up to 300 pages, 8 at a time, 25 s budget; over budget it is marked partial and the model is told only part was checked).
- A call's data is removed **5 minutes after the call ends**. **Shared** datasets (public job posts) stay **30 minutes after last use** and are reused by other calls. Neither is removed while a call using it is live.
- Sharing shares only the *download*. Every call filters, ranks and pages it for its own caller. Sharing is opt-in per tool, and is only safe for data that does not depend on the caller.
- One pool for all bots, capped by `WORKSPACE_MAX_BYTES` (default 10 GB); when full, the oldest idle data is deleted first.
- The model sees 5 compact jobs per turn (title, employer, place, salary, skills), "next page" from memory, and details on demand via `get_job_details`.

**Measured live**
- 20,560-job search: 206 pages, 71.7 MB downloaded in about 16 s, stored as a 793 KB file.
- Second caller, different city, same search: 0.08 s, no NCS request. After a voice-server restart the first read back from MinIO took 1.7 s.
- Searching the whole 25,756-row set takes about 0.12 s.

**Components**
- Backend: `services/workspace_service.py`, `routers/workspace.py`, scheduler job (every 30 s), indexes, MinIO helpers, settings.
- Voice server: `utils/workspace.py`, integration in `tool_registry.py`, call-end notice in `api/bot.py`.
- Frontend: sidebar tab **Workspace** (above Tool Calling), bot cards → each bot's calls (with live / "removed in m:ss" status) → each call's datasets, a spreadsheet-style **View data** modal (row numbers, sticky header, all columns, filter, 50/100/200 rows per page across the whole dataset, CSV export), and a workspace chip on each tool call in Tool Calling. `/tool-calling?meeting_id=` deep-links to a call.

### 4.5 Place handling and honest results

- `places` parameter on the job search (a list); `utils/place_resolver.py` resolves each entry in order: anywhere → colloquial alias → state → district → city in the pincode directory → near-identical spelling. Unrecognised names are reported, never guessed.
- Several places are answered from **one** download and returned grouped by place (3 jobs per place, next page moves all places along).
- For the eShram bot the profile-home default is **off** (`search_location_from_profile: false`). A search with no place goes back to the model once ("pass the caller's places, or `["India"]`"), and goes nationwide if it insists. Other bots keep the old behaviour.
- Prompt and tool definitions corrected (section 5).

---

## 5. NCS API findings (tested live)

The save-profile API (`POST /integration-service/api/jobseeker/profiles/save-profile`) was probed with deliberately invalid values so nothing could be saved:

- It **requires only**: `userId`, `clientId`, `gender`, `dateOfBirth`, `stateId`, `districtId`, `pincode`.
- Validation reported nothing about degree, qualification, specialization, skills or industries, so those are **optional**. The docs and our own tool/prompt overstated this.
- It validates the date of birth ("must be in the past") and returns "Invalid request format" for a malformed gender/date.
- There is **no API to read a saved profile**. The only lookup returns the thin record above. So "change only my location" cannot be a read-modify-write today.
- NCS cannot filter job search by place, which is why the full-download design exists.

Not tested (would have written to a real profile): whether a save that omits education **erases** education already stored.

---

## 6. Limitations (read this section before relying on the bot)

### 6.1 The model

The bot's LLM is `google/gemma-4-26B-A4B-it`: a mixture-of-experts model with roughly 4B parameters active per token. It is asked to follow a prompt of about 30,000 characters of conditional rules, plus tool schemas and tool results written as instructions. Observed behaviour in real calls:

- Ignores a tool result's `success: false` and tells the caller the action worked.
- Invents values for required fields it does not have (a birthday, a gender, an ID).
- Does not pass a value the caller said earlier (the district, the places).
- Follows a schema flag over a prompt instruction when they conflict (a `required` pincode beat "never ask for the pincode").
- Believes a tool limitation ("I can only search one place at a time") and acts on it.

**Everything we built compensates for this in code. None of it makes the model reason better.** Each new tool or flow can fail in a way we have not seen yet.

### 6.2 What our checks are, and what they are not

The grounding/validation we added is **deterministic and cheap**: name matching, alias tables, placeholder lists, required-field checks, strict location matching. It is not a trained classifier and has real limits:

- **Placeholder and fake-value lists are lists.** They catch `1990-01-01` and `ANY`. They do not catch `1985-07-12` invented by the model. We cannot prove a value came from the caller.
- **No grounding against the caller's actual words.** The caller speaks Hindi; ASR output is noisy ("आठ लाख दो" for a pincode); the model translates to English. We do not verify that a value in a tool call appears in what the caller said.
- **Place resolution is name-based.** It handles NCS names, an alias table and the pincode directory's city names. It does not understand misspellings beyond a near-identical match, Hindi/other-language place names, or neighbourhood-level places that are not in the directory.
- **Aliases are hand-curated.** The India Post → NCS alias file covers the high-volume mismatches; about 136 rare spellings remain unmatched and are asked about, not guessed.
- **A weak model can still ignore the new error messages.** "NOT DONE" and "PLACE_NEEDED" make the right behaviour likelier; nothing forces it.

### 6.3 Platform and data limits

- NCS has no place filter, no profile read, and posts have no district. Whatever the model says about a job comes from our compact copy of NCS data.
- NCS data quality is poor (massive duplicate and test postings). Counts such as "2 jobs in Delhi" can be genuinely correct and still look wrong to a caller.
- The first big search takes about 16 s (206 pages). The tool's existing hold messages cover the wait; over 25 s the download is cut and marked partial.
- Shared datasets are only appropriate for caller-independent data. Enabling sharing on the wrong tool would leak one caller's data to another.
- The pincode derived from a district is the district's most common pincode (Patna gave 804451, not the 800002 the caller said). It is used only when the caller gives none.
- India Post data is a snapshot in a tenant mapping; it needs refreshing like any mapping.

### 6.4 Verification gaps

- **No real voice call was placed** by us. Live checks used the real handlers, real NCS (read-only search; profile saves were stopped before any request), real MinIO and the real backend, with scripted arguments.
- The **dashboard Workspace tab was built, type-checked and deployed, but not viewed while logged in.** Its API routes were tested through the backend test client.
- `tests/` folders in the voice server and backend need `pytest`, which is not installed in the containers; those suites were **not run**. The new test scripts are standalone (`python test_x.py`) and were run.
- The only live write path we did not exercise is a *successful* NCS profile save.

---

## 7. What a real classifier / better model needs (scope for the next stage)

Today's approach fixes failures one pattern at a time. To make the bot dependable *in general* (new organisations, new tools, other languages) the missing piece is a component that decides, for each tool argument, **where its value came from** and whether the call should proceed. Requirements:

### 7.1 Slot grounding (the highest-value item)

- For every argument the model passes, classify: **from the caller's words this call**, **from their record**, **derived by the platform**, or **invented**. Invented values are blocked and turned into a question.
- Needs the conversation transcript at tool time (the voice server has it in the model context), **multilingual** handling (Hindi/Devanagari, Hinglish, other Indian languages), and tolerance for ASR errors, number words ("आठ लाख दो"), and dates spoken in words.
- Candidate approaches: a small instruction-tuned model used as a *verifier* (not the dialogue model); span extraction (NER) for places, numbers, dates, names, with a gazetteer; or constrained extraction of slots straight from each user turn into the facts store, so the dialogue model never has to copy them.

### 7.2 Intent / state classification

- A classifier for the caller's current intent (search jobs, update profile, register, post a job, small talk) and the flow state, so that the right tool and the right required fields are enforced by code, not by a 30,000-character prompt.
- Would let the prompt shrink to per-flow sections loaded on demand, which is the main lever for a small model.

### 7.3 Data and evaluation

- **Labelled data**: the 380 stored calls with transcripts and tool events are a starting corpus; they need labelling (intent, slots and their sources, correct tool call per turn). Hindi-first, with some Telugu/English.
- **Replay harness as a regression suite.** We already replay recorded tool calls offline against the new engine (no previously successful call would be blocked). This should become an automatic evaluation run before any prompt, tool or model change.
- Metrics: slot accuracy per language, false-block rate (valid calls stopped), invented-value escape rate, task completion, turns to completion.

### 7.2b Model choice and latency

- Evaluate a stronger model **for turns that call tools** (or a router that uses one only when a tool call is needed) against the replay corpus before switching anything.
- Latency budget for a voice call is tight; any verifier/classifier must run in tens of milliseconds on the server or run in parallel with the dialogue model.

### 7.4 Governance and operations

- Per-organisation configuration of rules, aliases, placeholders and error hints is already data-driven; it needs a UI (currently edited by a migration script).
- A config **lint**: flag required-but-unfillable parameters, contradictory descriptions and prompt/schema conflicts (the pincode "required" vs "never ask" conflict and the hidden `gender`/`dateOfBirth` variables were both found only by reading live calls).
- Ask NCS for: a **profile read** endpoint (or a partial-update save), a **place filter** (or bulk export) on job search, a district on job posts, and the true required-field list.

---

## 8. What is live right now (eShram bot only)

- `agent_config.field_resolution` (NCS location + education rules, error hints, placeholder values).
- `agent_config.workspace` for `search_job_posts` (shared, key arguments `FromDate`, `ToDate`, `jobTitles`, `genderPreference`, `HighestEducation`).
- `agent_config.search_location_from_profile: false`.
- Tool changes in the NCS cluster: `save_jobseeker_profile` (state/district added, pincode optional with "never ask", gender/dateOfBirth visible and described, education/skills/industries optional, circular pincode mapping removed), `create_job_post` (six-pincode mapping removed), `search_job_posts` (`places` added).
- Live prompt updated to match `prompt.txt`.
- Other eShram bots (`eShram-CC`, `eShram-CC-Smart`) are **not** switched on; add them to `AGENT_TYPES` in the migration script when ready.

### Configuration reference

| Setting | Where | Default |
|---|---|---|
| `WORKSPACE_MAX_BYTES` | backend env (compose) | 10 GB |
| `WORKSPACE_TTL_SECONDS` | backend env (one timer: every dataset is deleted this long after its last use) | 1800 |
| `JOB_SEARCH_WINDOW_DAYS` | voice server env (job search always covers this many days back) | 90 |
| `WORKSPACE_CLEANUP_INTERVAL_SECONDS` | backend env | 30 |
| `WORKSPACE_CALL_MEMORY_BYTES` | voice server env | 5 MB |
| `WORKSPACE_PROCESS_CACHE_BYTES` | voice server env | 256 MB |
| `MINIO_ENDPOINT` etc. for the backend | compose (added: the backend `.env` pointed at `localhost:9000`, so the backend could not read MinIO from inside Docker; this also affected "View data") | `minio:9000` |

### Rollback

- Remove `agent_config.field_resolution`, `agent_config.workspace`, or `agent_config.search_location_from_profile` from the bot to turn each feature off. Tool edits are harmless without them. A backup of the tool cluster and bot config taken before the first change is in the session scratchpad (`backup_live_*.json`).

---

## 9. Files

**Voice server** (`voice_2_voice_server/`)
- New: `utils/call_facts.py`, `utils/field_resolver.py`, `utils/pincode_locations.py`, `utils/mapping_index.py`, `utils/workspace.py`, `utils/place_resolver.py`, `data/india_post_aliases.json`, `test_field_resolution.py`, `test_workspace.py`.
- Changed: `utils/tool_registry.py`, `utils/ncs_locations.py`, `utils/job_location_index.py`, `api/bot.py`.

**Backend** (`voicera_backend/`)
- New: `app/services/workspace_service.py`, `app/routers/workspace.py`, `test_workspace.py`.
- Changed: `app/config.py`, `app/main.py`, `app/database_init.py`, `app/services/batch_scheduler.py`, `app/storage/minio_client.py`, `app/models/schemas.py`.

**Frontend** (`voicera_frontend/`)
- New: `app/(dashboard)/workspace/page.tsx`, `components/workspace/workspace-section.tsx`, `components/workspace/dataset-viewer-dialog.tsx`, `app/api/workspace/**` (BFF routes).
- Changed: `lib/api.ts`, `components/app-sidebar.tsx`, `app/(dashboard)/tool-calling/page.tsx`, `components/tool-analytics/tool-analytics-section.tsx`, `components/tools/tool-trace-waterfall.tsx`.

**Repo level**
- New: `migration/configure_ncs_field_resolution.js` (idempotent, dry-run by default), `issue.md`.
- Changed: `docker-compose.yml`, `prompt.txt`.
- Nothing is committed.

## 10. Tests (all executed in this session)

Voice server, from `voice_2_voice_server/` inside the container: `python test_workspace.py`, `test_field_resolution.py`, `test_job_search_widening.py`, `test_tool_calling_v4.py`, `test_ncs_masters.py`, `test_master_overlay.py`, `test_job_titles_mapping.py` — all pass.
Backend, from `voicera_backend/`: `python test_workspace.py` — passes (uses a throwaway Mongo database and an in-memory MinIO stand-in).

The new tests cover, among others: the exact failing call from the logs, a non-NCS organisation through the same engine, the strict district matcher, shared reuse and its lifetimes, the pool cap and eviction, org isolation, partial downloads, storage/registry failures degrading gracefully, three-place search, the ask-once place guard, fake-value rejection and the NOT DONE marker.

---

## 11. Suggested next steps, in priority order

1. **Place a real call** per scenario (profile update, three-place search, location-only update) and read the tool events in the Workspace and Tool Calling tabs.
2. **Build the replay corpus into an automatic evaluation** (section 7.3); run it before every prompt, tool or model change.
3. **Prototype slot grounding** (section 7.1) on the existing corpus to measure how often the model passes ungrounded values today.
4. **Evaluate a stronger model for tool-calling turns** against that corpus.
5. **Shrink the prompt into per-flow sections** once an intent classifier exists.
6. **Ask NCS** for the profile read endpoint, a partial-update save, a place filter and a district on job posts.
7. **Config lint** for tools and prompts; then a dashboard editor for `field_resolution` and `workspace`.
8. Switch the other eShram bots on after the first real-call review.
