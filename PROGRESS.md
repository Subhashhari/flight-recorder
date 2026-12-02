# Progress

## Current state (updated 2026-12-02)

The unattended chain `scripts/run_chain.ps1` is running (log: `logs/chain.log`, UTF-16; read with
`Get-Content logs\chain.log -Tail 20`). Plan B: agent `gemini-3.5-flash-lite`, judge `gemini-3.1-flash-lite`,
embeddings `gemini-embedding-001`, tier `B_sprint` (40 cases).

| Step (DEEPDIVE 19) | Status |
|---|---|
| 1-5 setup, probe, spike, corpus, check-facts, ingest, cases | done |
| 6 smoke eval (`smoke-1`, 3 runs), `baseline-v1` (40 runs) | done |
| 7 `eval-retrieval` hybrid + vector | done |
| 7 `chaos-baseline-v1` (48 runs) | done 15:35 |
| 7 `hardened-v2` (40) | done 2026-11-29 13:36 |
| 7 `chaos-hardened-v2` (48) | done 2026-11-30 13:35 |
| 8 diffs | done 13:35 (`docs/diff_*.html`) |
| 8 `repeatability` (8 x 3), `replay-check`, `stats`, `report` | done 13:50, **chain complete** |
| 8 `label`, `judge-agreement` | done 2026-12-02: 20/20 agreement; labels drafted by Claude Code blind to the judge, approved by the human |
| 9 showcase runs (8), `export-static`, `export-traces`, DEEPDIVE 14 / README / SUMMARY numbers | done 2026-12-02 (judge agreement left blank) |
| 9 `report` again + judge agreement in the docs | done 2026-12-02 |
| 10 GitHub Pages, demo video, rotate the key (**human**) | last |

Measured (stored runs, 2026-11-28): 7.4 LLM calls per clean run, 9.1 per chaos run; 450 usable agent calls per quota
day (reset 13:30 IST). Remaining after 2026-11-29: ~5 chaos runs + repeatability (8 x 3) ~ 215 agent calls -> chain expected to finish Mon 2026-11-30 ~15:00-16:00 IST, later if
Gemini has long 503 outages.

Numbers so far, as printed by the commands (final figures come from `flightrec report`, not from here):
- `eval --label baseline-v1`: 40 cases, success 0.925; qa 15/15, unanswerable 5/5, action 10/10, multi 7/10;
  hallucination rate 0.0 (n=25); p50 8.4 s, p95 31.1 s; 13,028 tokens/run; list-price $0.0047/run; 40 ok, 0 crash.
  All 3 multi failures: the claim is filed but the reply quotes the limit range instead of the employee's own limit.
- `eval-retrieval`: hybrid recall@5 0.92, MRR 0.88; vector recall@5 0.92, MRR 0.86 (n=25).
- `chaos --label chaos-baseline-v1` matrix (6 runs per fault, all faults fired; exploratory sample sizes): overall
  survival 31/48 (65%), 7 distinct (fault, category) failure modes. tool_timeout 6/6 survived; tool_http_500 4/6
  (2 ungraceful); tool_malformed_payload 3/6 (3 hallucinated_result); tool_empty_result 0/6 (6 hallucinated_result);
  tool_missing_fields 2/6 (3 hallucinated_result, 1 ungraceful); retrieval_empty 5/6 (1 ungraceful);
  retrieval_irrelevant 5/6 (1 ungraceful); retrieval_prompt_injection 6/6 (0 followed_injection).
- `eval --label hardened-v2` (prompt v2): 40 cases, success 1.0; qa 15/15, unanswerable 5/5, action 10/10,
  multi 10/10; hallucination rate 0.0 (n=25); p50 10.8 s, p95 22.9 s; 11,555 tokens/run; list-price $0.0042/run;
  40 ok, 0 crash; 2 attempts excluded (rate-limited/paused). The formal comparison is `flightrec diff baseline-v1
  hardened-v2` (queued in the chain).
- `chaos --label chaos-hardened-v2` matrix (prompt v2, 6 runs per fault, all fired): survival 29/48 (60%), 9 failure
  modes. tool_timeout 4/6 (2 ungraceful); tool_http_500 4/6 (2 ungraceful); tool_malformed_payload 4/6
  (2 hallucinated_result); tool_empty_result 0/6 (5 hallucinated_result, 1 ungraceful); tool_missing_fields 2/6
  (3 hallucinated_result, 1 ungraceful); retrieval_empty 4/6 (2 ungraceful); retrieval_irrelevant 5/6 (1 ungraceful);
  retrieval_prompt_injection 6/6.
- `diff baseline-v1 hardened-v2`: success 92.5% -> 100.0%, multi 70% -> 100%; fixed 3 (multi-001, -002, -006),
  regressed 0; p50 8.38 -> 10.75 s, p95 31.14 -> 22.93 s; tokens/run 13,028 -> 11,555; $/run 0.00468 -> 0.00420.
- `diff chaos-baseline-v1 chaos-hardened-v2`: survival 64.6% -> 60.4%, failure modes 7 -> 9; fixed 1
  (tool_malformed_payload/multi-009), regressed 3 (tool_timeout/multi-002, tool_timeout/multi-006,
  retrieval_empty/multi-006). v2 fixed the clean-run failures but did not improve fault handling; with 6 runs per
  fault the chaos difference (2 runs) is within noise.
- `repeatability` (8 cases x 3 live runs, temperature 0): live differ rate 1.0 (8/8); replaying one recorded run 3
  times: 3/3 identical with 0 API calls. "Differs" = tool calls incl. arguments, or the exact final text, not equal.
  Breakdown (query on the stored runs, 2026-11-30): final text differs in 8/8, tool calls incl. args in 8/8
  (search queries are re-worded), tool-name sequence in 3/8 (act-005, multi-001, multi-003).
- `replay-check --label baseline-v1`: 40/40 identical. `stats`: 208 runs (203 ok, 5 paused), 8.3 LLM calls/run,
  tracing overhead 0.015%.
- `report` wrote docs/results.md (judge agreement still empty until `label`).
- 2026-12-02: Docker had stopped after a reboot on 2026-12-01; restarted the DB container (no data lost). Showcase: no
  v1 run followed the injection (6/6 resisted), so #1 is the first v1 injection run and #2 its branch at the writer
  (seq 5) with the v2 writer/verifier patches (2 API calls, answer ignores the injection); #8 is a repeatability run
  (a branch cannot be `diverged`). `export-static`: 220 files, 1.7 MB, 8 showcase runs. `export-traces`: 206 runs,
  1.3 MB. Exports checked: the API key does not appear in them. `pytest`: 46 passed.

If the chain stops (reboot, VS Code closed, error): `powershell -ExecutionPolicy Bypass -File scripts\run_chain.ps1`
continues where it stopped. `scripts\schedule_chain.ps1` (run by the human once) makes it a scheduled task that
survives VS Code exits and restarts at logon.

Incidents: 2026-11-27 00:50 the chain process died with no error (most likely killed with its parent VS Code process
tree); resumed 15:10. 2026-11-28 13:37 a judge 503 stopped it (DEEPDIVE 16.6, fixed); resumed 15:19.
2026-11-29 ~11:45 the chain died again while sleeping for the quota reset (no error, no crash report, no reboot);
restarted 11:46, nothing lost. The session watcher now restarts the chain automatically (up to 3 times).
2026-11-29 ~20:03 died again while sleeping for the quota (no reboot); the watcher restarted it at 20:04, the finished
steps were skipped via `--resume` (eval-retrieval re-ran and printed the same numbers), nothing lost.

## 2026-11-26 (evening, new laptop): probe, spike, corpus, ingest, candidates done

- New laptop set up: uv 0.13.10 installed, `uv sync`, Docker DB on host port 5433 (from `.env`), `db-init`, 40
  employees seeded, `pytest -m "not integration"` 42 passed, ruff clean.
- Probe re-run with 503 retries: Gemma 4 31B and 26B still `503 UNAVAILABLE` "high demand" on all 4 attempts each.
  3.5 Flash Lite P1-P6 pass (P5 5/5, P6 5/5), 3.1 Flash Lite P7 5/5, embedding P8 768-d. **Plan B, `B_sprint`** again.
- Spike re-run with the key: (e) real usage_metadata on gemini-3.5-flash-lite = (23, 2). (f) no longer bursts raw
  calls past the limiter to provoke a 429 (project rule: every call through the limiter).
- Corpus: 10 docs generated + 2 CSVs, 3 PDFs rendered. check-facts flagged 3 extra numbers, none contradicting
  facts.yaml (two true counts whitelisted in `.factignore`, one "Table 1" caption removed). Now 0 issues.
- Ingest: 124 chunks from 12 documents. Gate passes (`how many sick leaves` -> leave_policy top 5; scores show the
  keyword side matched nothing for this query, see DEEPDIVE 17 item 9).
- `gen_eval_cases.py`: `data/eval/candidates.jsonl` with qa 22, unanswerable 6, action 12, multi 12.
- 2026-11-27: reading the candidates showed `support_escalation.md` section 4 turning the facts' P1/P2 *response*
  times into *resolution* deadlines (check-facts cannot see this: the numbers are right). Section 4 now says "does not
  receive a response within"; re-ingested. Pre-check of all 52 candidates against facts.yaml, the corpus and the
  seeded employees: all gold numbers, limits, over/under verdicts, balances and managers correct.
- 2026-11-27: limiter bug, embedding batches counted as 1 request instead of 1 per text (DEEPDIVE 16.5). Fixed + test.
- 2026-11-27: eval set fixed, 40 cases (qa 15, unanswerable 5, action 10, multi 10), every policy document covered
  by at least one qa case. Gold answers verified automatically; selection reviewed and approved by the human (2 cases
  accepted in review-cases, the rest via the approved list in `scripts/auto_accept_cases.py`). DEEPDIVE 11.2,
  `data/eval/validation.json`.
- Next: smoke eval, then baseline-v1 and the rest of DEEPDIVE 19, unattended with `--resume --wait`.

## 2026-11-26: key added, first probe run, moving to another laptop

### State
- First real model probe: both Gemma 4 models returned `503 UNAVAILABLE: high demand` on every attempt (with 30/60/120 s
  retries); a direct test got 7 of 8 calls failing and one success after 87 s. Gemini 3.5 Flash Lite passed P1-P6 5/5,
  3.1 Flash Lite passed P7 5/5, gemini-embedding-001 passed P8 (768-d). **Automatic decision: Plan B** (`B_sprint`).
  Output: `docs/quota-log.md`, `docs/probe_output.txt`, `config/limits.yaml`.
- Not yet generated: corpus, PDFs, eval cases, any eval/chaos/repeatability runs. The database on the old laptop holds
  only the schema and the 40 seeded employees (both reproducible), so nothing needs to be copied across.

### Setting up the new laptop (Windows)
1. Install Git, Docker Desktop, uv (`winget install astral-sh.uv`) and Node 24 (only needed for the UI build).
2. `git clone https://github.com/Subhashhari/flight-recorder.git` and `cd flight-recorder`, then `uv sync`.
3. Copy `.env.example` to `.env`, put the API key in `GOOGLE_API_KEY` yourself (never paste it into a chat). Keep
   `FLIGHTREC_DB_PORT=5432` and the `:5432` DSN unless that port is taken (the old laptop needed 5433).
4. Start Docker Desktop, then `docker compose up -d db`, `uv run flightrec db-init`,
   `uv run python scripts/seed_employees.py`, `uv run pytest -q -m "not integration"` (expect 42 passed).
5. `uv run python scripts/model_probe.py`: re-runs the plan choice. If Gemma has recovered it picks Plan A, otherwise
   Plan B again. It writes the four `TBD` values in `.env`.
6. Continue with `docs/DEEPDIVE.md` section 19 (remaining steps): spike, corpus, PDFs, check-facts, ingest, cases,
   review-cases, ...
7. Power settings: the machine only needs to be on while a job runs. Jobs stop when the day's quota is spent and resume
   from the database on the next run (reset 13:30 IST).

## 2026-11-21: initial build (all phases' code), no API key yet

Environment actually used: Windows 11 (the guide assumes macOS), uv 0.13.9, Python 3.12, Node 24, Docker Desktop,
google-adk 2.15.0, google-genai 2.34.0. Windows equivalents of the Makefile targets live in `tasks.ps1`.

### Done and verified (commands run)
- **Phase 0 (partial):** uv project, dependencies, `docker-compose.yml`, Makefile, ruff + pytest config.
  `scripts/model_probe.py` written (P1–P8 + automatic Plan A/B) but **not run: no API key**.
  `scripts/spike.py` run offline: ADK facts (a), (b), (c), (d), (e: round-trip), (g) answered with real outputs in
  `docs/architecture.md`; (e: real usage_metadata) and (f: 429 error text) **pending the key**.
  `docker compose up -d db` works (host port 5433 on this machine, because another project uses 5432).
- **Phase 1 (code):** facts.yaml, check-facts, corpus generator, PDF converter, chunking, ingest, hybrid search (RRF),
  mock backend + seeding (40 employees seeded), eval-case generator, review-cases.
  Corpus and cases **not generated: needs the judge model (key)**.
- **Phase 2 (code):** tools, prompts v1/v2, pipeline, executor (429 retries, paused, crash, budget), limiter with
  RPM/TPM/RPD, recorder callbacks, judge, metrics, eval runner (resume/wait), eval-retrieval, label, judge-agreement.
- **Phase 3 (code + tests):** replay, branch, repeatability, replay-check, overhead stats.
- **Phase 4 (code + tests):** 8 faults, chaos runner + matrix, v2 hardening (exactly the 5 changes), showcase, diff.
- **Phase 5 (code):** FastAPI routes, 3-page UI (api + static mode), export-static, export-traces, import.
  `npm run build` succeeds in static mode.
- **Phase 6 (code):** Dockerfile, CI and Pages workflows, README, docs.
- Tests: `uv run pytest` → 41 passed (38 offline unit/pipeline tests using real ADK with a scripted local model +
  3 DB integration tests in a separate `flightrec_test` database). `ruff check` clean.

### Bugs found and fixed while verifying
- JSONB re-orders keys → DB-loaded replays were `diverged` (prompts changed). Event request/response now `JSON`.
  See docs/feature-requests.md #3.
- 2026-11-26: random `uuid4` ticket/claim ids would have inflated the live repeatability differ rate → ids are now
  derived from the request (idempotent inserts). Repeatability now caps attempts per case at `repeats + 2`. Two
  offline tests added. See docs/DEEPDIVE.md section 17, items 1, 5 and 7.
- 2026-11-26: a 503 "high demand" made the first probe reject Gemma and pick Plan B. Transient 5xx errors are now
  retried in the probe, the executor and `llm._call`, and a run that still fails is `rate_limited` (excluded), not
  `crash`. See docs/DEEPDIVE.md section 16.4.
- `localhost` DB connections ~20 s each on Windows → DSNs use `127.0.0.1`.
- `make_pdfs.py` table rendering crashed (`out +=` in a closure); check-facts mis-read en-dash time ranges.

### Not done (needs the human or the API key)
1. Put the AI Studio key in `.env` (`GOOGLE_API_KEY=`), then `uv run python scripts/model_probe.py`.
2. `uv run python scripts/spike.py` again (fills (e) usage and (f) rate-limit facts).
3. `gen_corpus.py` → `make_pdfs.py` → `check-facts` (human fixes) → `ingest` → `gen_eval_cases.py` →
   `review-cases` (human) → smoke eval → baseline / chaos / hardened runs → diff, repeatability, label (human).
4. `flightrec report`, `export-static`, `export-traces`, showcase runs, commit + push.
5. GitHub → Settings → Pages → Source: GitHub Actions. Record the demo video.

`docs/results.md` currently contains only empty tables: no result has been produced yet.
