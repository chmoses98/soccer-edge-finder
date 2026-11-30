# ACTIONABLE SOCCER SLATE (latest state, not evidence)

slate `slate-20261130T013521Z-4a4f46` · generated 2026-11-30T01:35:21.422380Z · trigger `kalshi_capture:slate_refresh` · mode `reprice_only`

**Kalshi prices observed 2026-11-30T01:32:01.322579Z (CURRENT at publish; CURRENT until 2026-11-30T01:52:01.322579Z, STALE after 2026-11-30T02:02:01.322579Z).** After that instant every price below is STALE_PRICE / NO ACTION: run REFRESH SOCCER SLATE.

model board generated 2026-11-30T00:19:12.982455Z · simulations this update: 0 · Odds API calls this update: 0 (credits 0) · reprice 0.08s

**NO BETS** — every model family x market family x horizon is RESEARCH_ONLY: no contract side is bet_permitted; RESEARCH_CANDIDATE rows are shadow analysis only

## Fixtures

| kickoff | fixture | model | lineup | reference | context | priced | no model |
|---|---|---|---|---|---|---|---|
| 2026-11-30T03:00:00Z | Cruz Azul vs León (mex.liga_mx) | VALID (CURRENT) | unconfirmed (CURRENT) | UNAVAILABLE | CURRENT | 81 | 1 |

## Candidates on CURRENT prices (15; RESEARCH_ONLY = analysis, never a bet)

| fixture | contract | side | price | model p [80%] | fee-adj EV | worst case | bet up to | ref p | best | action |
|---|---|---|---|---|---|---|---|---|---|---|
| Cruz Azul vs León | home wins by more than 1.5 | yes | 0.2900 | 0.472 [0.305, 0.636] | +0.167 | +0.056 | 0.34 | - | * | RESEARCH_CANDIDATE |
| Cruz Azul vs León | Result: home | yes | 0.5300 | 0.689 [0.543, 0.819] | +0.142 | +0.052 | 0.58 | - | * | RESEARCH_CANDIDATE |
| Cruz Azul vs León | home team total over 2.5 | yes | 0.2500 | 0.427 [0.253, 0.616] | +0.164 | +0.040 | 0.28 | - | * | RESEARCH_CANDIDATE |
| Cruz Azul vs León | home wins by more than 2.5 | yes | 0.1300 | 0.277 [0.137, 0.434] | +0.139 | +0.036 | 0.16 | - |  | RESEARCH_CANDIDATE |
| Cruz Azul vs León | home team total over 1.5 | yes | 0.5300 | 0.675 [0.518, 0.827] | +0.128 | +0.026 | 0.55 | - |  | RESEARCH_CANDIDATE |
| Cruz Azul vs León | Result: away | no | 0.7800 | 0.866 [0.779, 0.937] | +0.074 | +0.025 | 0.8 | - |  | RESEARCH_CANDIDATE |
| Cruz Azul vs León | Second-half result: home | yes | 0.4300 | 0.566 [0.418, 0.712] | +0.118 | +0.023 | 0.45 | - | * | RESEARCH_CANDIDATE |
| Cruz Azul vs León | First half: home wins by more than 1.5 | yes | 0.1300 | 0.221 [0.118, 0.342] | +0.083 | +0.010 | 0.13 | - | * | RESEARCH_CANDIDATE |
| Cruz Azul vs León | away wins by more than 1.5 | no | 0.9200 | 0.954 [0.916, 0.983] | +0.029 | +0.010 | 0.93 | - |  | RESEARCH_CANDIDATE |
| Cruz Azul vs León | Result: draw | no | 0.7600 | 0.823 [0.760, 0.887] | +0.051 | +0.010 | 0.77 | - |  | RESEARCH_CANDIDATE |
| Cruz Azul vs León | Exact score 3-0 (home-away) | yes | 0.0500 | 0.080 [0.051, 0.108] | +0.026 | +0.008 | 0.05 | - | * | RESEARCH_CANDIDATE |
| Cruz Azul vs León | home team total over 0.5 | yes | 0.8400 | 0.896 [0.824, 0.959] | +0.047 | +0.005 | 0.84 | - |  | RESEARCH_CANDIDATE |
| Cruz Azul vs León | First-half result: home | yes | 0.4000 | 0.511 [0.378, 0.652] | +0.094 | +0.003 | 0.4 | - | * | RESEARCH_CANDIDATE |
| Cruz Azul vs León | Exact score 1-1 (home-away) | no | 0.8900 | 0.920 [0.888, 0.954] | +0.024 | +0.003 | 0.89 | - |  | RESEARCH_CANDIDATE |
| Cruz Azul vs León | First team to score: away | no | 0.6500 | 0.732 [0.618, 0.832] | +0.066 | +0.002 | 0.65 | - | * | RESEARCH_CANDIDATE |

## Counts

```
action_NO_EDGE: 124
action_NO_QUOTE: 23
action_RESEARCH_CANDIDATE: 15
contract_sides: 162
fixtures: 1
fixtures_model_invalidated: 0
fixtures_model_missing: 0
```

Removed (kicked off): 1

Each input has its own timestamp and freshness (model, kalshi, reference, lineup, context). Recompute at READ time: a price is CURRENT only before its `action_valid_until` (= kalshi.current_until); after that treat it as STALE_PRICE / NO ACTION and run REFRESH SOCCER SLATE. Only action == ACTIONABLE permits a bet (bet_permitted). Every model family is RESEARCH_ONLY, so RESEARCH_CANDIDATE is analysis only. Never pair a probability from this file with a price from another file or another time.
