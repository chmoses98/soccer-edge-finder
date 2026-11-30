# ACTIONABLE SOCCER SLATE (latest state, not evidence)

slate `slate-20261130T213559Z-1fdc26` · generated 2026-11-30T21:35:59.319956Z · trigger `kalshi_capture` · mode `reprice_only`

**Kalshi prices observed 2026-11-30T21:32:34.003307Z (CURRENT at publish; CURRENT until 2026-11-30T21:52:34.003307Z, STALE after 2026-11-30T22:02:34.003307Z).** After that instant every price below is STALE_PRICE / NO ACTION: run REFRESH SOCCER SLATE.

model board generated 2026-11-30T20:27:57.159392Z · simulations this update: 0 · Odds API calls this update: 0 (credits 0) · reprice 0.22s

**NO BETS** — every model family x market family x horizon is RESEARCH_ONLY: no contract side is bet_permitted; RESEARCH_CANDIDATE rows are shadow analysis only

## Fixtures

| kickoff | fixture | model | lineup | reference | context | priced | no model |
|---|---|---|---|---|---|---|---|
| 2026-12-02T20:00:00Z | Aston Villa vs Everton (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 48 | 0 |
| 2026-12-02T20:00:00Z | Bournemouth vs Brighton & Hove Albion (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 49 | 0 |
| 2026-12-02T20:00:00Z | Brentford vs Arsenal (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 49 | 0 |
| 2026-12-02T20:00:00Z | Chelsea vs Crystal Palace (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 87 | 0 |
| 2026-12-02T20:00:00Z | Coventry City vs Ipswich Town (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 84 | 0 |
| 2026-12-02T20:00:00Z | Hull City vs Nottingham Forest (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 81 | 0 |
| 2026-12-02T20:00:00Z | Liverpool vs Sunderland (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 83 | 0 |
| 2026-12-02T20:00:00Z | Manchester City vs Leeds United (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 87 | 0 |
| 2026-12-02T20:00:00Z | Newcastle United vs Manchester United (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 54 | 0 |
| 2026-12-02T20:00:00Z | Tottenham Hotspur vs Fulham (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 14 | 0 |

## Candidates on CURRENT prices (5; RESEARCH_ONLY = analysis, never a bet)

| fixture | contract | side | price | model p [80%] | fee-adj EV | worst case | bet up to | ref p | best | action |
|---|---|---|---|---|---|---|---|---|---|---|
| Hull City vs Nottingham Forest | Result: away | no | 0.5100 | 0.741 [0.526, 0.914] | +0.213 | +0.093 | 0.6 | - | * | RESEARCH_CANDIDATE |
| Hull City vs Nottingham Forest | Result: home | yes | 0.2400 | 0.476 [0.228, 0.739] | +0.223 | +0.052 | 0.28 | - |  | RESEARCH_CANDIDATE |
| Brentford vs Arsenal | Result: away | no | 0.5000 | 0.660 [0.495, 0.811] | +0.143 | +0.041 | 0.54 | - | * | RESEARCH_CANDIDATE |
| Brentford vs Arsenal | Result: home | yes | 0.2500 | 0.381 [0.218, 0.569] | +0.118 | +0.006 | 0.25 | - |  | RESEARCH_CANDIDATE |
| Liverpool vs Sunderland | Result: away | yes | 0.0900 | 0.188 [0.070, 0.333] | +0.092 | +0.001 | 0.09 | - | * | RESEARCH_CANDIDATE |

## Counts

```
action_NO_EDGE: 55
action_NO_QUOTE: 1212
action_RESEARCH_CANDIDATE: 5
contract_sides: 1272
fixtures: 10
fixtures_model_invalidated: 0
fixtures_model_missing: 0
```

Each input has its own timestamp and freshness (model, kalshi, reference, lineup, context). Recompute at READ time: a price is CURRENT only before its `action_valid_until` (= kalshi.current_until); after that treat it as STALE_PRICE / NO ACTION and run REFRESH SOCCER SLATE. Only action == ACTIONABLE permits a bet (bet_permitted). Every model family is RESEARCH_ONLY, so RESEARCH_CANDIDATE is analysis only. Never pair a probability from this file with a price from another file or another time.
