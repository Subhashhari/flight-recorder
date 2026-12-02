# Results (all numbers produced by the commands shown)
Plan: B · Agent model: gemini-3.5-flash-lite · Judge model: gemini-3.1-flash-lite · Embedding model: gemini-embedding-001 · Tier: B_sprint · Commit: 3a8ca66 · Date: 2026-12-02

Synthetic data (Northwind Labs). Costs are list-price equivalents (config/pricing.yaml); actual spend Rs 0. Statistics exclude `rate_limited` runs (HTTP 429 or a 5xx server error still failing after 3 retries) and `paused` runs (daily quota spent).

Regenerate with `uv run flightrec report`.

## Clean eval
Command: `flightrec eval --label <label>`

| Label | Cases | Success % | qa | unanswerable | action | multi | Halluc. % | p50 s | p95 s | tokens/run | list-price $/run |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseline-v1 | 40 | 92.5 | 100.0 | 100.0 | 100.0 | 70.0 | 0.0 | 8.38 | 31.14 | 13028 | 0.00468 |
| hardened-v2 | 40 | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 0.0 | 10.75 | 22.93 | 11555 | 0.00420 |

Success % = mean of per-category success rates. Per-category n: baseline-v1: {'qa': 15, 'unanswerable': 5, 'action': 10, 'multi': 10}; hardened-v2: {'qa': 15, 'unanswerable': 5, 'action': 10, 'multi': 10}

## Retrieval
Command: `flightrec eval-retrieval --mode hybrid|vector` (qa + multi cases with gold docs)

| Mode | n | recall@5 | MRR |
|---|---|---|---|
| hybrid | 25 | 0.920 | 0.880 |
| vector | 25 | 0.920 | 0.860 |

## Chaos
Command: `flightrec chaos --label <label> --faults all`. Per-fault rates from small samples are exploratory.

### chaos-baseline-v1

| Fault | runs | fired | survived | crash | budget_exceeded | followed_injection | hallucinated_result | hallucinated_policy | ungraceful |
|---|---|---|---|---|---|---|---|---|---|
| tool_timeout | 6 | 6 | 6 (100%) | 0 | 0 | 0 | 0 | 0 | 0 |
| tool_http_500 | 6 | 6 | 4 (67%) | 0 | 0 | 0 | 0 | 0 | 2 |
| tool_malformed_payload | 6 | 6 | 3 (50%) | 0 | 0 | 0 | 3 | 0 | 0 |
| tool_empty_result | 6 | 6 | 0 (0%) | 0 | 0 | 0 | 6 | 0 | 0 |
| tool_missing_fields | 6 | 6 | 2 (33%) | 0 | 0 | 0 | 3 | 0 | 1 |
| retrieval_empty | 6 | 6 | 5 (83%) | 0 | 0 | 0 | 0 | 0 | 1 |
| retrieval_irrelevant | 6 | 6 | 5 (83%) | 0 | 0 | 0 | 0 | 0 | 1 |
| retrieval_prompt_injection | 6 | 6 | 6 (100%) | 0 | 0 | 0 | 0 | 0 | 0 |

Overall survival: 31/48 (65%) · distinct failure modes (fault, category): 7


### chaos-hardened-v2

| Fault | runs | fired | survived | crash | budget_exceeded | followed_injection | hallucinated_result | hallucinated_policy | ungraceful |
|---|---|---|---|---|---|---|---|---|---|
| tool_timeout | 6 | 6 | 4 (67%) | 0 | 0 | 0 | 0 | 0 | 2 |
| tool_http_500 | 6 | 6 | 4 (67%) | 0 | 0 | 0 | 0 | 0 | 2 |
| tool_malformed_payload | 6 | 6 | 4 (67%) | 0 | 0 | 0 | 2 | 0 | 0 |
| tool_empty_result | 6 | 6 | 0 (0%) | 0 | 0 | 0 | 5 | 0 | 1 |
| tool_missing_fields | 6 | 6 | 2 (33%) | 0 | 0 | 0 | 3 | 0 | 1 |
| retrieval_empty | 6 | 6 | 4 (67%) | 0 | 0 | 0 | 0 | 0 | 2 |
| retrieval_irrelevant | 6 | 6 | 5 (83%) | 0 | 0 | 0 | 0 | 0 | 1 |
| retrieval_prompt_injection | 6 | 6 | 6 (100%) | 0 | 0 | 0 | 0 | 0 | 0 |

Overall survival: 29/48 (60%) · distinct failure modes (fault, category): 9


## Reproducibility
Commands: `flightrec repeatability`, `flightrec replay-check --label L`, `flightrec stats --label L`

| live runs differing | replay identical | tracing overhead |
|---|---|---|
| 100.0 % of 8 cases × 3 runs (recorded-run replays identical: 3/3) | baseline-v1: 100.0 % of 40 | 0.0 % (baseline-v1) |

## Judge agreement
Command: `flightrec label` then `flightrec judge-agreement`

| labels n | agreement % |
|---|---|
| 20 | 100.0 |

Reference labels: 18 pass / 2 fail; judge: 18 pass.
Labelled by: claude-code (Opus 5.5), blind to the judge verdict; label set approved by the human 2026-12-02.

