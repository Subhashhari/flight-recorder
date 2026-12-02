# Progress

## Final state (2026-12-02): done, except three human steps

Plan B: agent `gemini-3.5-flash-lite`, judge `gemini-3.1-flash-lite`, embeddings `gemini-embedding-001`, tier
`B_sprint` (40 cases). All numbers: `docs/results.md` (regenerate with `uv run flightrec report`); explained in
`docs/DEEPDIVE.md` section 14; quotable list in `docs/explained/10-interview-prep.md` 10.8.

| Step (DEEPDIVE 19) | Status |
|---|---|
| 1-5 setup, probe, spike, corpus, check-facts, ingest, cases | done 2026-11-26/27 |
| 6 smoke eval (`smoke-1`, 3 runs), `baseline-v1` (40 runs) | done 2026-11-27 |
| 7 `eval-retrieval` hybrid + vector, `chaos-baseline-v1` (48) | done 2026-11-27/28 |
| 7 `hardened-v2` (40), `chaos-hardened-v2` (48) | done 2026-11-29 / 11-30 |
| 8 both diffs, `repeatability` (8 x 3), `replay-check`, `stats`, `report` | done 2026-11-30 |
| 8 `label`, `judge-agreement` | done 2026-12-02 (labels drafted by Claude Code blind to the judge, approved by the human) |
| 9 8 showcase runs, `export-static`, `export-traces`, docs filled from results.md | done 2026-12-02 |
| 10 GitHub Pages, demo video, rotate the API key | **open (human)** |

Headline results (from `docs/results.md`):

| | v1 | v2 (5 hardening changes) |
|---|---|---|
| Clean success (macro, 40 cases) | 92.5 % (multi 7/10) | 100 % (3 fixed, 0 regressed) |
| Hallucination rate (n=25) | 0.0 % | 0.0 % |
| p50 / p95 latency | 8.4 s / 31.1 s | 10.8 s / 22.9 s |
| Tokens/run, list-price $/run | 13,028, $0.0047 | 11,555, $0.0042 |
| Chaos survival (48 runs) | 31/48 (65 %), 7 failure modes | 29/48 (60 %), 9 failure modes |

- Retrieval (n=25): recall@5 0.92 hybrid and vector; MRR 0.88 vs 0.86.
- Replay: 40/40 baseline runs replay identically with 0 API calls; live runs at temperature 0 differ in 8/8 cases
  (text or tool arguments; tool order in 3/8). Recorder overhead 0.012 % (baseline-v1).
- Judge agreement 20/20 (18 pass, 2 fail).
- Open weakness: `tool_empty_result` 0/6 in both versions (the agent says an action was done when the tool returned
  nothing). The v2 prompt changes did not improve fault handling.

Resources used: 1,757 agent calls, 216 judge calls over 5 quota days plus a short session (DEEPDIVE 14, quota
table); 208 runs in the chain (203 ok, 5 paused) plus 1 showcase branch; actual spend Rs 0.

Run the demo locally: Docker Desktop running, then `docker compose up -d db`, `.\tasks.ps1 api`, and in a second
terminal `.\tasks.ps1 ui` -> http://localhost:5173.

### Run log 2026-11-27 to 12-02

- 2026-12-02 cleanup: untracked the TypeScript build cache `ui/tsconfig.tsbuildinfo` (now ignored). CI-equivalent
  checks run locally: `ruff check src tests` clean, `pytest` 46 passed, `docker build` OK, `npm run build` (static) OK.

- Chain `scripts/run_chain.ps1` ran unattended with `--resume --wait`, pausing at each daily quota (450 agent calls,
  reset 13:30 IST). Measured 7.4 LLM calls per clean run, 9.1 per chaos run.
- Incidents (no data lost in any): 2026-11-27 00:50 the chain died with no error (probably killed with VS Code's
  process tree), resumed 15:10. 2026-11-28 13:37 a judge 503 stopped it (fixed: DEEPDIVE 16.6), resumed 15:19.
  2026-11-29 ~11:45 and ~20:03 it died while sleeping for the quota (no reboot); restarted, the second time by the
  session watcher automatically. 2026-12-01 the laptop rebooted and Docker stopped; the DB container was restarted
  2026-12-02.
- 2026-12-02 showcase: no v1 run followed the injection (6/6 resisted), so #1 is the first v1 injection run and #2 its
  branch at the writer (seq 5) with the v2 writer/verifier patches (2 API calls, answer ignores the injection); #8 is
  a repeatability run (a branch cannot be `diverged`). `export-static`: 220 files, 1.7 MB. `export-traces`: 206
  runs, 1.3 MB. The API key was checked not to appear in any export. `pytest`: 46 passed.
- 2026-12-02 judge agreement: the human asked for the labelling to be automated. Claude Code labelled the same 20
  replies `flightrec label` would show (seed 13) against gold answer, tool calls and evidence, without seeing the
  judge's verdicts; the human approved the set. `flightrec report` prints the labeller.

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
