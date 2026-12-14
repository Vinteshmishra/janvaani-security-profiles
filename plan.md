# JanVaani: implementation plan (revision 2)

*Planned 27 Nov 2026. Phases 0, 1, and 2 are completed and verified on `text-based-widget`.*
*Paths are relative to `src/`. The three apps were moved under `src/` (`src/voicera_backend`, `src/voice_2_voice_server`, `src/voicera_frontend`).*

---

## How to read this plan

Each phase has the same parts:
- **What changes for you**, in plain words.
- **Why** (evidence).
- **How**, with the files and functions involved.
- **Tests.**

The phases are in priority order. Phase 1 and Phase 2 are the big ones. Phase 3 is small. Phase 4 holds items that are parked for later.

| # | Phase | What you will see when it is done | Size | Status |
|---|---|---|---|---|
| 0 | Commit the `src/` move | Nothing; clean base | XS | [x] Completed (`7139b47`) |
| 1 | Pre/post tools as one block + better tool trace UI | Each tool can run helper tools before and after it. One confirmation covers the whole block. The trace shows each step separately. | L | [x] Completed (`133313f`) |
| 2 | Job search intelligence | Fewer "place not recognised" failures. "Delhi or Mumbai?" after "Bangalore" works correctly. Fast, exact search over stored jobs. | L | [x] Completed (`64edaa1`) |
| 3 | Chat widget: language selector + mic icon | Language picker inside the consent popup. A mic button (placeholder, wired to Bhashini later). | S | [x] Completed |
| 4 | Semantic turn detection + DTMF keypad | Semantic/rules turn gate + interactive DTMF dialpad & digit processing for voice bot. (Schema mapping parked for later). | M | [x] Completed |

---

## Context

You asked for three things:
1. **Pre/post tools.** Tool calling needs "pre" and "post" tools that act as dependencies of a main tool. They are confirmed once as a single block, and each step can still be inspected on its own in the dashboard. The UI should be improved and responsive.
2. **Chat widget.** It needs a mic icon (Bhashini STT and transliteration come later, as placeholders for now) and a language selector during consent, covering 22 Indian languages plus English.
3. **Job search.** Job search should stop failing on place names. It should also handle follow-ups like "what about Delhi or Mumbai?" correctly, using the workspace memory that already stores downloaded jobs, with an internal query (SQL) over that data.

Your decisions from this session:
- **Pre/post failure:** record the failure and continue. If the main tool depends on the failed step (it uses that step's output, or the step is marked required), the main tool fails too.
- **Tool type:** a purpose field (`fetch`, `action`, `lookup`, `custom`), separate from the HTTP method.
- **Confirmation timing:** read-only pre-tools run **before** the single confirmation, so the bot can confirm with real data. Steps that change data run only after the "yes".
- **City switch:** keep the role, search the new cities, and keep the earlier city's results in memory. Search the stored workspace data with a generated internal query.
- **Place fixing:** rules first, then an LLM suggestion. The suggestion is accepted **only** if the place exists in the NCS master list.
- **Languages:** 22 scheduled languages plus English, each written in its own script, and the admin can limit the list per bot.

---

## Evidence from the live system (janvaani-main, last ~50 failed calls)

I pulled the most recent failed tool calls from the dashboard API (`/api/tool-analytics/calls`) and their traces.

| Failure | Count | Example | Root cause |
|---|---|---|---|
| `save_jobseeker_profile` LOCATION_MISSING | 9 | Caller gave `preferredLocations: ["Delhi"]`, or `state: "West Bengal"` with no district | Where the caller *lives* and where they *want work* are mixed up. A state alone gets the same generic "need pincode or state+district" message. |
| `save_jobseeker_profile` MISSING_REQUIRED_FIELD | 9 | `specialization: "Not Applicable"` for a 10th-pass caller is dropped, then reported "missing" | `call_facts.py:50` treats "not applicable" as a placeholder and strips it. School-level qualifications have no specialization in `mapping/Speacialization master.csv`. |
| `search_job_post` "Missing value for required parameter: keyword" | 4 | Caller said only "Mirzapur" or "Khunti" | There is no search memory. A follow-up that only names a place loses the role. |
| `search_job_post` PLACE_NOT_FOUND | 4 | "Banaras", "Rakhnau" (Lucknow), "Heerapatchi", "Dubai" | No alias for Banaras to Varanasi. Speech-to-text misspellings beat the strict fuzzy cutoff (`place_resolver.py:29`, 0.86). |
| Wrong place resolved (not a failure, a wrong search) | several | `["Sonpur","Ichapur","Parada","West Bengal"]` became **Uttar Pradesh**/Balrampur; `["English Bazar","Malda"]` became **Bihar**/Siwan | `resolve_places` resolves each item on its own (`place_resolver.py:174-189`), so the state in the same list is ignored. |
| `register_jobseeker` DISTRICT_NOT_FOUND | 1 | "Hoshangabad" | The rename to Narmadapuram exists in `data/india_post_aliases.json:166`, but the registration path does not use the alias table. |
| `create_job_post` 400 | 1 | district "West Tripura" vs pincode 799102 (Sepahijala) | The district comes from the LLM and the pincode from a lookup. Nothing checks them against each other before the API call. |
| `apply_job_post` 404 "Job not found with ID: 1" | 3 | jobId 1, 7483, 7524 | The model used the list position or a guessed ID instead of the real job ID it was shown. |
| `get_*_by_mobile` start tool missing mobileNumber | 8 | `custom_fields` has only `UniqueID` | The caller number is a landline or DID. It should be reported as "skipped", not "failed". |

Other patterns in successful calls:
- The same search was run 2 or 3 times in a row with identical arguments.
- `places: ["India"]` was recorded as `state: "India"`.
- "any job" downloaded **26,000 rows / 89 MB** per call.

---

## Phase 0: Housekeeping [Completed in commit `7139b47`]
- [x] Commit the `src/` move by itself (no code change), so later diffs stay readable. About 555 files show as moved, and the commit goes on the current branch only (`text-based-widget`). No pull request, and no co-author line (your saved preference).
- [x] Update the paths in `CLAUDE.md`, the Makefile, `docker-compose*.yml`, `Jenkinsfile.prod` and `nginx.conf` if any still point at the old locations. Check this before the commit, because a broken build path would only show up at deploy time.
- [x] **Set up a test environment.** Checked on 27 Nov: Python 3.13 and SQLite FTS5 are available, but `pytest`, `loguru`, `pipecat` and `mongomock` are **not installed**, so the existing tests cannot run yet. Create a virtualenv under the scratchpad (not in the repo) and install from the existing `requirements.txt` files **at their pinned versions** (no upgrades, as CLAUDE.md requires). Record the baseline: which existing tests pass **before** any change. Any test that fails at baseline is reported as pre-existing, not as something we broke.
- [x] Take the baseline failure counts from the live dashboard (last 48 hours, by failure code) so Phase 2 can be compared against it afterwards.

---

## Phase 1: Pre/post tools as one block, plus a better tool trace [Completed in commit `133313f`]

### What changes for you
- [x] In the tool editor, each tool gets a **Type** (Fetch / Action / Lookup / Custom), plus two lists: **Run before** and **Run after**.
- [x] Each step in those lists is another tool from the same bot. For each step you set:
  - which values it receives;
  - whether it is **required**;
  - whether its result is shown to the bot.
- [x] At runtime the bot calls the main tool once. The platform then:
  1. Runs the read-only pre-steps.
  2. Asks the caller **once** to confirm, if the main tool needs confirmation. The confirmation can mention what the pre-steps found ("I'll register you in Sepahijala district, OK?").
  3. Runs the data-changing pre-steps, then the main tool, then the post-steps.
- [x] If a step fails, it is recorded and the block continues, **unless** the main tool needs that step's output or the step is marked required. In that case the whole block stops and the bot gets one clear error.
- [x] In Tool Analytics, a call shows **one block row** that expands into each step: request, response, timing, status and what the bot saw.

```
LLM calls register_jobseeker
 └─ Block
     ├─ pre  (read-only) lookup_pincode_district   ✓ 120 ms
     ├─ ⏸ one confirmation ("…in Sepahijala district, OK?")  → caller: yes
     ├─ pre  (action)    create_session            ✓ 300 ms
     ├─ MAIN             register_jobseeker        ✓ 640 ms
     └─ post (action)    send_welcome_sms          ✗ timeout → recorded, block still OK
```

### Data model (backend)
- [x] `voicera_backend/app/models/schemas.py`:
  - Add the new fields to `ToolAdvancedFields` (around line 236). Create, update and `ToolConfig` all inherit from it.
    - `tool_type: Literal["fetch","action","lookup","custom"] | None`. When it is unset, it is derived from the method: GET means fetch, anything else means action.
    - `pre_tools: List[ToolStep]` and `post_tools: List[ToolStep]`.
  - New `ToolStep` model (`extra="forbid"`):
    - `tool` (a tool name in the same bot)
    - `args` (bindings that reuse the existing `ToolParameterSource`)
    - `required: bool = False`
    - `show_result_to_bot: bool = False`
    - `enabled: bool = True`
- [x] `voicera_backend/app/services/tool_service.py`:
  - Add the new keys to the `_sanitize_tool` whitelist (around line 525). Today any new key is silently dropped.
  - In `_validate_advanced_fields` and `validate_tool_payload`, check that:
    - the step exists in the same bot;
    - the step is not the tool itself;
    - there is no loop (extend `dependency_cycle_error` / `_agent_graph_error` so pre/post edges count alongside variable dependencies);
    - nesting depth is at most 2.
  - Do the same in `tool_cluster_service.add_tool_to_cluster` and `update_cluster_tool`.
- [x] `voicera_backend/app/services/agent_service.py`: `_normalize_tool_calling_settings` (around line 405) rebuilds tools from a fixed key list. Add the new keys so they survive agent create.
- [x] Fix the outdated "timing is config only" comments (`schemas.py:578-590`, `tool_service.py:653-658`). Timing is already live in the runtime.
- [x] Old tools have no `pre_tools` or `post_tools`, so they behave exactly as today.

### Runtime (`voice_2_voice_server/utils/tool_registry.py`)
- [x] **Tool lookup by name.** `build_custom_tool_schemas_and_handlers` (around 3736) builds a per-call map of every tool in this bot, including start/after tools and steps the LLM never sees. Today only the LLM-visible handlers are reachable by name.
- [x] **One block runner.** A new `run_tool_block()` is used by:
  - the LLM handler (`handler`, around 3232);
  - the lazy producer path (`_run_producer`, around 2505);
  - start/after tools (`run_lifecycle_tools._run_one`, around 3846).

  Every step goes through the existing `execute_tool_call`, so SSRF checks, auth, cache, retries and the bulkhead/breaker in `tool_guard.py` all apply unchanged.
- [x] **Order inside `handler`:**
  1. Argument normalisation and `_prepare_arguments` (unchanged).
  2. Read-only pre-steps (type fetch/lookup).
  3. The existing confirmation state machine (around 3407-3560). Its prompt text now includes the projected pre-step results.
  4. Action pre-steps, then `_run_execution` (main), then post-steps.
- [x] **Confirmation covers the block.** The existing `confirmation_state` record and `idempotency_key` are reused. Post-steps run inside the block, so the "already completed" short-circuit (3512-3540) does not re-run them.
- [x] **Failure rule:**
  - A step is a **hard dependency** when `required` is true, or when the main tool binds to one of its outputs (detected with the existing `dependency_map` in `tool_variables.py`).
  - A hard failure aborts the block with one error, using the existing early-exit pattern at 3321-3350.
  - A soft failure is recorded and the block continues.
- [x] **What the bot sees.** By default, only the main tool's result. A step's result is added under `steps.<name>` only when `show_result_to_bot` is set, and it goes through the same trimming and masking (`_result_for_llm`, `_mask_for_display`).
- [x] **Analytics.** Each step is recorded with `timing` set to `pre`/`post` and a `block_id` plus `parent_tool` (`_record_event` at around 2579, and `utils/metrics/tool_call_collector.py`). The backend `ToolCallEvents` gets an index on `block_id` (`voicera_backend/app/database_init.py:280-325`).

### Tool trace UI (frontend, responsive)
Files:
- `voicera_frontend/components/tool-analytics/tool-analytics-section.tsx` (1167 lines; `EventCard` at 465, `CallSpaceOverview` at 327)
- `voicera_frontend/components/tools/tool-trace-waterfall.tsx`
- `voicera_frontend/components/tools/tool-test-extras.tsx`

Changes:
- [x] **Split the file.** Break `tool-analytics-section.tsx` into `CallList`, `CallTimeline`, `BlockCard`, `StepCard` and `JsonInspector`. No behaviour change in that commit.
- [x] **Timeline.** Events grouped by `block_id`. A block shows pre, main and post with status chips and latency. Each step expands to tabs:
  - **Request**: method, URL, headers masked, body.
  - **Response**: status, body, and the bytes read.
  - **Bot saw**: exactly what reached the LLM.
  - **Variables**: produced and used.
  - **Errors**: category and source.
- [x] **More detail per event** (already collected, not shown today):
  - `arguments_raw` vs `arguments_final` as a diff (this would have shown "Not Applicable" being dropped);
  - `search_scope` (requested vs applied places);
  - workspace dataset rows and bytes, plus `reused`;
  - cache hit/miss;
  - retry attempts.
- [x] **JSON inspector.** Collapsible tree, search, copy path, copy value. Large bodies are virtualised.
- [x] **Responsive layout:**
  - Below `md`, the list and the detail become stacked pages with a back button.
  - Tables become cards.
  - The waterfall becomes a vertical list.
  - No horizontal page scroll. Long JSON scrolls inside its own box.
- [x] **Tool editor** (`components/assistants/tools-config-section.tsx`, `components/integrations/tool-clusters-section.tsx`):
  - Type select and type badge next to the method badge.
  - Two step lists, "Run before" and "Run after", with drag-to-reorder, a tool picker limited to the same bot, argument binding via the existing `parameter-source-editor.tsx`, and required / show-to-bot toggles.
- [x] **Dependency graph.** Draw pre/post edges (`components/tools/tool-v4.ts:455` `buildDependencyGraph`, and `tool-dependencies-view.tsx`).
- [x] **Test Tool.** Show the whole block run with each step's result (`voicera_backend/app/services/tool_execution_service.py`).
- [x] **Types.** `voicera_frontend/lib/api.ts` (1281-1388).

### Tests
- [x] **Backend:**
  - Extend `voicera_backend/test_tool_calling_v4.py` to cover model round-trip, whitelist, step validation, the mixed loop check, and old tools unchanged.
  - Add a pytest file under `tests/` that uses the mongomock `db` fixture (`tests/test_tool_blocks.py`).
- [x] **Runtime:** new `voice_2_voice_server/tests/test_tool_blocks.py`, following `tests/test_tool_channel_filter.py`. Cases:
  - read-only pre runs before confirmation;
  - action steps wait for the "yes";
  - soft failure continues;
  - hard failure (required, or output dependency) aborts;
  - post runs once and not on a duplicate;
  - `show_result_to_bot` on/off;
  - depth and loop guard.
- [x] **Frontend:** `tsc` and `next build`, verified cleanly.

---

## Phase 2: Job search intelligence [Completed in commit `64edaa1`]

### 2A. Understanding place names [Completed]

**What changes for you.** "Banaras", "Rakhnau", "Hoshangabad", "Sonpur, West Bengal" and "English Bazar, Malda" all resolve to the right district. When the system really cannot tell, the bot asks with a best guess ("Did you mean Lucknow?") instead of a generic "say it again".

How, in `voice_2_voice_server/utils/place_resolver.py`, `ncs_locations.py`, `data/india_post_aliases.json`:
1. [x] **Use the rest of the list as context.** `resolve_places` makes two passes:
   - First find any state names in the list.
   - Then resolve the other items **inside those states**: filter `directory.locate_place` by state, and prefer districts of that state.
   - A district named in the same list (Malda) beats a postal-directory guess (English Bazar to Siwan).
2. [x] **More aliases.** Add Banaras/Benares to Varanasi, Prayag to Prayagraj, Gurgaon to Gurugram, and renamed districts (Hoshangabad to Narmadapuram, Ahmednagar to Ahilyanagar, and so on). Build the list from the NCS master and India Post data, not by hand.
3. [x] **Phonetic match for speech errors.** Add an Indic-aware phonetic key (normalise vowels, treat r/l and v/w and similar as close, collapse doubled letters) next to the fuzzy match, so "Rakhnau" matches Lucknow. Keep the 0.86 cutoff for plain fuzzy matching, and make phonetic matches a separate, lower-confidence tier.
4. [x] **LLM suggestion, checked against the master.**
   - When an item is still unresolved, one small LLM call (reusing the OpenAI-compatible client pattern in `services/llm_lid.py`, with a hard timeout of about 1.5 s) returns candidate `{state, district}` pairs.
   - A candidate is accepted **only** if it exists in `ncs_states_districts.json`.
   - High confidence is used directly. Otherwise the error tells the bot to confirm the guess with the caller.
   - Results are cached in process by normalised text.
5. [x] **One resolver for every tool.** Registration, profile and job-post creation all use the same resolver and aliases. Today the Hoshangabad alias works in search but not in registration.
6. [x] **Pincode wins over a spoken district.** When both are present and disagree (the West Tripura case), use the pincode's district and say so in the result, instead of sending a mismatch to the NCS API.
7. [x] **Fix `["India"]`.** Store it as nationwide (no state filter), not as `state: "India"`.

### 2B. Search memory and exact search over the workspace [Completed]

**What changes for you.**
- [x] The bot remembers the current search: role, cities, filters, and which jobs it already read out.
- [x] "Anything in Delhi or Mumbai?" after "driver jobs in Bangalore" keeps the role (driver), searches Delhi and Mumbai, groups the results by city, and can still answer "and Bangalore?" without a new download.
- [x] Questions like "how many?", "the highest salary?", "only full-time" and "the second one" are answered exactly from the stored jobs.

What exists today:
- The workspace (`utils/workspace.py`) already downloads the whole keyword result once.
- The cache key ignores the place, which is why the second city showed `reused: true`.
- Filtering, ranking and paging are Python loops over those rows (`_postprocess_job_results`, `tool_registry.py:1314`).
- What is missing is **memory of the search** and a **query layer**.

How:
1. [x] **Search state per call** (`session_values["_job_search"]`):
   - fields: `{role/keyword, jobTitles, places[], filters, dataset_ids, shown_job_ids[], last_results_by_place}`;
   - updated after every search;
   - returned to the bot in each search result as a short `search_context` ("role: driver · places: Delhi, Mumbai · earlier: Bangalore (12) · already read out: 5");
   - this tells the model what is included, what was excluded and what was already said.
2. [x] **Follow-up rules in code, not only in the prompt:**
   - **Role carryover.** If a search has places but no `keyword`, reuse the role from the search state instead of failing with "keyword missing" (the 4 live failures).
   - **City switch.** New `places` replace the active places, and the old places stay in `last_results_by_place`. The bot can include them by passing `include_previous_places: true`. The prompt line in `prompt.txt:66` is updated to match.
   - **Do not repeat jobs.** Jobs already read out are skipped unless the caller asks again.
   - **Identical repeat.** The same search signature (`_search_signature`, around line 627) within the call returns the cached page plus "already told the caller", instead of re-running.
3. [x] **Query layer over stored jobs**, using SQLite from the Python standard library (no new dependency):
   - Each workspace dataset is loaded into an in-memory SQLite table **once per call**, with columns from the workspace `fields` config.
   - The text index uses FTS5 over title and skills.
   - The bot **never writes SQL**. It fills a typed `job_query` spec (fields: `role_terms`, `places`, `min_salary`, `max_experience`, `job_type`, `exclude_shown`, `sort`, `group_by_place`, `count_only`, `page`).
   - Code compiles that spec into **parameterised SQL** over a fixed column whitelist. This gives exact counts, sorting and grouping without any risk of the model running arbitrary SQL.
   - The existing Python filter or rank functions stay as the fallback, and a flag lets you compare the two.
   - A new LLM-visible tool, `query_jobs` (or a mode on `get_more_results`), lets the bot answer "how many", "highest salary", "only Mumbai" and "the second one" without a new download.
4. [x] **Job IDs the bot can't get wrong.** Each job read out gets a short reference (J1, J2, ...) in the search state. `apply_job_post` accepts `jobRef: "J2"` or "the second one", and the runtime maps it to the real `jobId`. This fixes the "Job not found with ID: 1" failures.
5. [x] **"Any job" cost.** "any job" downloaded 26,000 rows (89 MB) per call. Mark generic keywords as "browse", fetch with place-first paging, and stop once enough rows for the requested places are found. The cap is set in workspace `max_pages` and `budget_ms`.

### 2C. Other fixes from the live data [Completed]
- [x] **Where the caller lives vs where they want work** (`save_jobseeker_profile`):
  - A clearer error and prompt: "home location (pincode, or state plus district) is required; preferred locations are separate".
  - When only a state is known, ask only for the district.
  - When the profile from `get_jobseeker_by_mobile` already has a home location, fill it in (`field_resolver._fill_from_facts`).
- [x] **Specialization for school-level qualifications.** Stop dropping a legitimate "Not Applicable" when the NCS API expects it. Verify against "Updated Jobseeker API -1st May.pdf" whether 10th/12th need no specialization or a specific value, and send that.
- [x] **Start tools without a mobile number.** Report "skipped: caller number not a mobile" instead of "failed", so analytics stop counting 8 false failures.

### Tests [Completed]
- [x] Extend `voice_2_voice_server/test_search_carryover.py`, `test_job_search_widening.py`, `test_field_resolution.py` and `test_ncs_masters.py`.
- [x] Add a place-resolution fixture built from the live failures: Banaras, Rakhnau, Hoshangabad, Sonpur+WB, English Bazar+Malda, Phoolbagh Kanpur, and Dubai (must still say "outside India").
- [x] New `tests/test_job_query.py` for spec-to-SQL compilation, the whitelist, counts, grouping by place, exclude-shown and `jobRef` mapping.
- [x] Replay check: re-run the arguments from the ~50 failed traces through argument preparation offline and count how many now succeed.

---

## Phase 3: Chat widget, language selector and mic icon [Completed]

### What changes for you
- [x] The consent popup gets a small **language** dropdown. It lists 22 Indian languages plus English, each written in its own script (हिन्दी, বাংলা, தமிழ், ...).
- [x] The chosen language fixes the bot's reply language for that chat. It is remembered in the browser.
- [x] A **mic icon** appears next to Send. For now it shows "Voice input coming soon" (or is hidden when the admin turns it off). The Bhashini STT and transliteration calls will be added later in prepared places.

### How
- [x] **Widget** (`voicera_frontend/public/widget/v1.js`):
  - [x] Language `<select>` inside the consent block (`ui.consent`, around 762-779). If consent was already given, a compact language chip appears in the header.
  - [x] The choice is stored with the consent key (around 85-99) and sent in `start` as `language` (around 475-484).
  - [x] Mic button next to `ui.send` (around 757-760), with CSS next to `.vc-send` (around 316) and its state handled in `updateControls` (around 425).
  - [x] Same changes in the dashboard test chat (`components/assistants/test-chat-dialog.tsx`, around 327-345).
- [x] **Server** (`voice_2_voice_server/api/text_bot.py`):
  - [x] `serve_chat` (around 507) accepts `language` and validates it against `LANGUAGE_NAMES` (`utils/text/script_detect.py:70-77`, which already holds 24 codes).
  - [x] It seeds `LanguageState` so the session starts locked to that language. Detection and `set_reply_language` still let the caller switch.
- [x] **Settings:**
  - [x] `agent_config.chat.languages` (list, default all) and `agent_config.chat.voice_input` (`off` | `placeholder` | `bhashini`).
  - [x] Exposed through `public_widget_appearance` (`utils/text/origin_gate.py:118`).
  - [x] Backend normaliser in `voicera_backend/app/services/agent_service.py`, types in `voicera_frontend/lib/api.ts:1159`, and the admin UI in the bot's chat settings.
- [x] **Bhashini placeholders** (not implemented now):
  - [x] `voice_2_voice_server/services/bhashini/transliterate.py` and an STT endpoint `POST /chat/stt/{widget_key}`, defined as interfaces that return "not configured".
  - [x] A hook point in `TextSession.handle_message` before `_detect_language` (around 411) for transliteration. It keeps the original text.

### Tests
- [x] Extend `voicera_backend/tests/test_text_agents.py` (settings normalisation) and `voice_2_voice_server/tests/test_text_bot.py`:
  - [x] the language in `start` seeds the session;
  - [x] an invalid code is ignored;
  - [x] an old widget without `language` is unchanged.
- [x] Extend `voicera_frontend/lib/widget-v1.test.ts` and `widget-e2e.test.ts`.

---

## Phase 4: Semantic turn detection and DTMF [Completed]
- **Schema mapping (A2UI-aligned).** [Parked for later]
  - Store a response schema per tool, inferred from Test results before the 4000-character truncation (`voicera_backend/app/services/tool_execution_service.py:412`).
  - Validate output paths and mapping columns against it.
  - Replace the free-text path inputs (`tool-outputs-editor.tsx`, `response-processing-editor.tsx`, `parameter-source-editor.tsx`) with schema-backed pickers.
  - Make mapping column lookup case-insensitive.
  - Reconcile the two copies of `tool_variables.py` (the backend copy lacks `param_collect`).
  - Needs `jsonschema` and the A2UI spec version confirmed.
- [x] **Semantic turn detection.** [Completed]
  - [x] A post-STT processor between `BargeInInterruptionProcessor` and `transcript.user()` (`api/bot.py:760-776`). Implemented `TurnGate` (`utils/turn_gate.py`) supporting `off`, `rules`, and `semantic` modes.
  - [x] Filler/backchannel rules filtering Hindi, English and Hinglish backchannels (uh, hmm, haan, acha, theek hai, etc.) while bot speaks, or holding fragments while caller is speaking.
  - [x] Per-bot flag in `agent_config.turn_detection_mode`, configurable via Assistant Call Management settings.
- [x] **DTMF.** [Completed]
  - [x] Interactive keypad in the voice test call dialog (`test-browser-dialog.tsx`) with toggle and digits (1-9, *, 0, #) allowing users to click numbers to select items asked by the bot.
  - [x] Digits flow over WebSocket (`{"event": "dtmf", "dtmf": {"digit": "..."}}`) parsed in `vobiz_serializer.py` as `InputDTMFFrame`.
  - [x] `DTMFProcessor` (`utils/dtmf_processor.py`) converts DTMF to `TranscriptionFrame`, triggers barge-in `InterruptionFrame` to stop bot speech on button press, and feeds digits into context.
  - [x] Configurable per-bot via `agent_config.dtmf_enabled` toggle in Assistant settings.

---

## Extra ideas (optional, tell me which you want)
1. **Failure replay in the dashboard.** A "Replay with current code" button on a failed event. It re-runs argument preparation (no API call) and shows whether the new resolver or carryover would have fixed it. This turns every live failure into a regression test.
2. **Shared job index per org.** Instead of every call downloading 26,000 jobs, a background job refreshes one shared SQLite or FTS index of all NCS jobs every N minutes. Every call queries it in milliseconds. This is the "search layer" from `archChange.md`, and Phase 2B's query layer is the first step towards it.
3. **Weekly failure digest.** Group `ToolCallEvents` failures by code and tool, and show a "top 5 fixes" card on the Tool Analytics page.
4. **Place confirmation phrasing.** When a phonetic or LLM match is used, the bot says the place back naturally ("Lucknow, right?") before searching. This costs one short turn and prevents wrong-city searches.
5. **Use pre-tools for NCS today.** Once Phase 1 lands, `register_jobseeker` can have a pre-tool for pincode to district lookup, and `create_job_post` a pre-tool that validates district against pincode. That moves NCS-specific Python logic into configuration, in line with the "any org with no code change" goal.

---

## Order of work
Phase 0, then Phase 2A, Phase 1, Phase 2B/2C, and Phase 3.

2A goes first because it is small and fixes live failures immediately. Phase 3 can run in parallel with anything. Each phase is a separate commit on the current branch, followed by a report covering files, tests run, results, compatibility and risks.

## Verification
- **Backend:** `cd src/voicera_backend && python3 test_tool_calling_v4.py && pytest tests/`
- **Voice server:**
  - `cd src/voice_2_voice_server && pytest`
  - the standalone scripts `python3 test_search_carryover.py`, `test_field_resolution.py`, `test_ncs_masters.py`, `test_tool_calling_v4.py`
  - the golden prompt fixtures (`tests/fixtures/prompt_golden/`) are updated only where the prompt intentionally changes
- **Frontend:** `cd src/voicera_frontend && npx tsc --noEmit && npm run build`, the `lib/*.test.ts` files, and a manual check at 375, 768 and 1280 px.
- **Backward compatibility:** an exported bot (`migration/bot_config_export/`) with no new fields loads and runs unchanged.
- **Live check after deploy:** pull `/api/tool-analytics/calls?status=failed` for 48 hours and compare the counts by failure code with the table above.
- No test is reported as passed unless it was actually run.

---

# Appendix A: Detailed design for parked items (from revision 1)

*These are the full designs behind Phase 4. Phase numbers inside this appendix refer to revision 1 and are not the same as the phases above. Paths use the pre-move names: `BE` = `src/voicera_backend/app`, `VS` = `src/voice_2_voice_server`, `FE` = `src/voicera_frontend`.*

## A.1 Findings that apply to the parked items
- There is no tool type or category field today. `method` is the only classifier (`BE/models/schemas.py:282`).
- There is no gate or explicit chaining today. The only mechanism is data-dependency producers (`VS/utils/tool_registry.py:2463`, `_ensure_producers`).
- `timing` start/during/after is live in the runtime, but the `BE` comments say "config only" (`BE/models/schemas.py:578-590`, `BE/services/tool_service.py:653-658`). That is stale and should be fixed.
- `tool_variables.py` exists in `BE/services/` and `VS/utils/`, and the two copies have **drifted**. The `BE` copy lacks `param_collect`. `tool_response.py` and `mapping_matcher.py` are identical copies. Any shared change must go into both.
- There is **no schema validation anywhere**. Output paths and mapping bindings are free-text, checked only for syntax. A wrong path returns `None` silently (`VS/utils/tool_variables.py:159-203`).
- No A2UI, A2A or jsonschema code exists. `jsonschema` is not in `requirements.txt`.
- Voice turn end is silence-only (`VS/api/bot.py:968-998`). There is no filler or noise filter besides `MIN_TEXT_CHARS=2` (`VS/services/bhashini/stt.py:99-156`). Pipecat is pinned at 0.0.98 and uses the legacy aggregator API.
- The text chat path has no mic, STT or transliteration (`VS/api/text_bot.py:3-5`). The existing `VS/utils/indic_translit.py` goes Devanagari to Latin only.
- There is no DTMF anywhere. SmartPing drops non-media events (`VS/serializer/smartping_serializer.py:172-190`), and Vobiz delegates to the base class.

## A.2 Schema validation and mapping bindings (A2UI-aligned)
Problem evidence: free-text paths that silently return `None`; case-sensitive columns in the matcher but case-folded in `mapping_index`; a response preview truncated at 4000 characters (`BE/services/tool_execution_service.py:412`) that breaks the path picker; a 404 envelope that differs between Test and runtime.

**Approach.** Store a JSON Schema per tool, inferred from a real sample. Validate every binding against it at save time and run time. Use an A2UI-style declarative binding model (typed components and data-model path references) as the description layer on top of the schema.

- **Dependency:** add `jsonschema` to `voicera_backend/requirements.txt` and, if needed, to `voice_2_voice_server/requirements.txt`. This is a new dependency, which CLAUDE.md forbids upgrading but not adding. **Needs your sign-off**, and I should confirm the A2UI spec version (I could not fetch it here).
- `BE/services/tool_execution_service.py:301-457`:
  - Infer a schema and a flat list of paths from the parsed response **before** truncation.
  - Return them alongside `response_preview`.
  - Make the Test endpoint use the same 404 envelope as runtime.
- Add `response_schema` and `sample_response` to `ToolAdvancedFields`, and to `_sanitize_tool`.
- Add `paths_in_schema()` next to `parse_path` / `extract_path` in **both** `tool_variables.py` copies. Reconcile the `param_collect` drift in the same change.
- `_validate_advanced_fields` and `_validate_parameter_source` (`tool_service.py:163-283`):
  - Check output paths and every `response_processing` path (`extract.path`, `total_path`, `dedupe.key`, `project.fields`, `filter.fields`, `rank_terms.weights` keys, `facets.fields`, `sort.field`) against the schema when one exists.
  - Check that the mapping exists, and that its `output` and key columns exist in it (the same check `mapping_service.validate_settings` does for the table).
  - Check that `var` names have a producer.
  - Return warnings by default and errors when strict.
- **Runtime, non-blocking:**
  - `tool_executor._execute_http` (~866-886): validate against the schema and attach `schema_violations` to the trace.
  - `_capture_outputs` (`tool_registry.py:2385`): report which declared outputs resolved to nothing.
  - `mappings.py:159-172`: split "mapping missing", "output column missing" and "no match".
- **Normalise column matching.** Make the matcher's column lookup case-insensitive like `mapping_index._column_name`.
- **Frontend:**
  - `tool-outputs-editor.tsx:205` (path input), `response-processing-editor.tsx` (raw textarea) and the `var` / `fallback_var` inputs in `parameter-source-editor.tsx:325-352` become schema-backed pickers.
  - Each path gets live status ("resolves to string in sample" or "not found, did you mean …") using `norm_key` fuzzy suggestions from `call_facts.py`.
  - Reuse `JsonPathPicker` and `joinJsonPath` (`tool-v4.ts:570`).
  - The picker works from the schema, not the truncated preview.
- **Import:** `tool_import_service.py` pulls the response schema from an OpenAPI `responses` block when present, and records it as `response_schema` (see `archChange.md:355`).

Tests: extend `test_field_resolution.py` and `test_master_overlay.py`. Add a schema-inference and path-validation unit test, and a test for mapping-column case folding.

## A.3 Semantic turn detection (voice)

- New processor `VS/utils/turn_gate.py`, placed in the pipeline between `BargeInInterruptionProcessor` (`bot.py:760-768`) and `transcript.user()` (`bot.py:776`).
- **Rule layer:** filler and backchannel lists for en, hi and other supported languages ("uh", "hmm", "haan", "acha", "ok"). Also a minimum-content check.
- **Completeness layer:** an optional small-LLM check for "complete vs mid-sentence". It reuses the OpenAI-compatible pattern of `services/llm_lid.py` and `utils/text/llm_language_detection.py`, with a strict latency timeout that falls back to pass-through.
- **Decisions:** `pass` (forward), `hold` (wait for the next final and merge), `drop` (noise). A held utterance is merged with the next final or released after a timeout. Dropping must call the aggregator `reset()`, as the existing code does.
- **Barge-in:** also extend `BargeInInterruptionProcessor.process_frame` (`bot_utils.py:466-483`) so a filler heard while the bot speaks does not interrupt.
- **Config:** add `turn_detection_mode` (`off` default | `rules` | `semantic`) next to `get_interruption_min_words` (`bot_utils.py:98`). Per bot, default off so existing bots are unchanged.
- Do not change VAD thresholds or the 0.05 s aggregation timeout. Log decisions, and never log the full transcript at INFO.
- Frontend: add a Turn detection select in the bot voice settings.
- Tests: `tests/test_turn_gate.py` with fixtures for fillers, mid-sentence fragments and complete utterances across languages. This needs a labelled set from you or from call logs.

## A.4 Chat widget: STT, transliteration and DTMF (beyond the placeholders in Phase 3)

- **Mic (STT):**
  - Widget: add a mic button beside `ui.send` in `FE/public/widget/v1.js` (`v1.js:757-760`, CSS near 316, `updateControls` 425). It records a short clip and fills the input for review before sending.
  - Server: a new `POST /chat/stt/{widget_key}` in `VS/api/server.py`. It sits behind `origin_gate.public_chat_denial` and `ChatLimiter` (`VS/utils/text/chat_limits.py`) and reuses the existing Bhashini / AI4Bharat STT (`ai4bharat_stt_server` `/transcribe`).
  - Config: a field in `agent_config.chat`, exposed through `public_widget_appearance` (`origin_gate.py:118`) and typed in `FE/lib/api.ts:1159` and `agent_service.py`.
  - Mirror the button in `test-chat-dialog.tsx:327-345`.
  - Third-party embeds need microphone permission from the host page. This is a risk to verify.
- **Transliteration:**
  - Server-side step in `TextSession.handle_message` (`text_bot.py:392`) before `_detect_language` (411).
  - Latin text flagged `needs_llm` (`script_detect.py:151`) is converted to the target script. A transliteration service endpoint is needed (none exists). An LLM fallback reuses the `LLMLanguageIDService` pattern (`text_bot.py:160-181`).
  - New event `{"type":"normalized","original","text"}` so the widget can show the corrected text. Persist the original (`text_bot.py:414`).
  - If the conversion looks wrong or ambiguous, an LLM turn re-analyses it ("if something goes wrong").
  - Cheap first step: add an instruction to `_prompt()` (`text_bot.py:317-330`) to interpret Roman-typed Indic input.
- **DTMF keypad:**
  - Text chat: a keypad popover in the widget. Digits go as `{type:"dtmf","digit"}`, handled in the receive loop (`text_bot.py:604-622`) by a new `handle_dtmf` that injects the digit into context (or a collect-digits mode for PIN and pincode).
  - Voice test dialog: a keypad in `test-browser-dialog.tsx` sending `{"event":"dtmf","dtmf":{"digit":"1"}}`. Verify that the pinned Pipecat base serializer emits `InputDTMFFrame`, otherwise add a branch in `vobiz_serializer.py:61-84`.
  - Voice: a `DTMFAggregator` processor after `transport.input()` (`bot.py:745`) turns digits into a user message and triggers an interruption.
  - Optional: a digit-to-tool map in agent config for IVR-style "press 1".
  - SmartPing stays `dtmf=false` and is out of scope.

## A.5 Open risks (from revision 1)
- `jsonschema` and the A2UI version need your confirmation.
- The Pipecat 0.0.98 serializer behaviour for DTMF is unverified (pipecat is not installed here).
- The semantic gate adds latency when the LLM layer is on. It needs a hard timeout and a labelled test set.
- The `tool_variables.py` drift between BE and VS must be reconciled before adding shared helpers.
- The transliteration service source (a Bhashini or AI4Bharat endpoint versus LLM-only) is not yet chosen.

---

# Readiness check (27 Nov 2026)

**Verdict: ready to start Phase 0 and Phase 2A now. Phase 1, 2B/2C and 3 are ready once the five defaults below are accepted. Phase 4 (parked) is not ready.**

## Decided (no further input needed)
- Pre/post failure rule: record and continue, unless the main tool depends on the step.
- Tool type: purpose field (fetch / action / lookup / custom), separate from the HTTP method.
- One confirmation per block. Read-only pre-steps run first so the confirmation can show real data.
- City switch: keep the role, search the new cities, keep earlier results in workspace memory, query stored jobs with a typed spec compiled to parameterised SQL.
- Place fixing: rules, then an LLM suggestion accepted only if it exists in the NCS master.
- Chat widget: 22 languages plus English, admin can limit the list, mic icon is a placeholder for Bhashini.

## Defaults I will use unless you say otherwise
1. **Gate scope:** per tool (inline and cluster tools). No per-bot override in this round.
2. **Step limits:** nesting depth 2, at most 5 pre-steps and 5 post-steps per tool, and a step may not target a tool that has its own steps unless depth allows it.
3. **Corrected retries after a confirmation:** keep today's behaviour (consent is per tool for the call), but any change to a protected field (mobile number, amount, location) asks again. The field list is per tool and defaults to empty, so existing bots are unchanged.
4. **Query layer:** SQLite from the Python standard library (FTS5 confirmed available), flag-controlled, with the current Python filter kept as the fallback.
5. **Rollout:** every new behaviour is off or backward compatible by default. The new job-search memory is on for the NCS bot only after the replay check passes.

## Known gaps and risks
- **Test environment is not set up yet** (see Phase 0). Until it is, no test result can be claimed.
- **Needs a live check, not just unit tests:** the NCS API behaviour for "Not Applicable" specialization on 10th/12th profiles, and whether `apply_job_post` takes the job ID from the search result.
- **Cost and latency:** the place-fixing LLM call has a 1.5 s limit and runs only when rules fail. Measure how often it fires.
- **Large files:** `tool_registry.py` is about 3,800 lines and `tool-analytics-section.tsx` about 1,200. Changes there are kept small and behind helpers, and the UI file is split in its own commit with no behaviour change.
- **Duplicated modules:** `tool_variables.py` exists in both the backend and the voice server and has already drifted. Phase 1 changes both and adds a small test that fails if they diverge again.
- **Shared test account:** the dashboard credentials were pasted in chat. They were used read-only and are not stored in the repo or in memory. Consider changing that password.
- **Not verified here:** Pipecat 0.0.98 DTMF behaviour and the A2UI spec (both in the parked phase).
