# ACTIONABLE SOCCER SLATE (latest state, not evidence)

slate `slate-20261203T152217Z-738bee` · generated 2026-12-03T15:22:17.610555Z · trigger `kalshi_capture:slate_refresh+new_fixtures` · mode `model_refresh_and_reprice`

**Kalshi prices observed 2026-12-03T15:18:53.329663Z (CURRENT at publish; CURRENT until 2026-12-03T15:38:53.329663Z, STALE after 2026-12-03T15:48:53.329663Z).** After that instant every price below is STALE_PRICE / NO ACTION: run REFRESH SOCCER SLATE.

model board generated 2026-12-03T15:07:17.231930Z · simulations this update: 0 · Odds API calls this update: 0 (credits 0) · reprice 0.10s

**NO BETS** — every model family x market family x horizon is RESEARCH_ONLY: no contract side is bet_permitted; RESEARCH_CANDIDATE rows are shadow analysis only

## Fixtures

| kickoff | fixture | model | lineup | reference | context | priced | no model |
|---|---|---|---|---|---|---|---|
| 2026-12-04T03:00:00Z | Monterrey vs Guadalajara (mex.liga_mx) | VALID (CURRENT) | unconfirmed (STALE) | UNAVAILABLE | CURRENT | 80 | 1 |
| 2026-12-05T12:00:00Z | FC Augsburg vs 1. FC Köln (ger.bundesliga) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-12-05T12:00:00Z | SC Freiburg vs TSG Hoffenheim (ger.bundesliga) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-12-05T12:00:00Z | RB Leipzig vs Mainz 05 (ger.bundesliga) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-12-05T12:00:00Z | Bayer Leverkusen vs Borussia Mönchengladbach (ger.bundesliga) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-12-05T12:00:00Z | Union Berlin vs Hamburger SV (ger.bundesliga) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-12-05T15:00:00Z | Aston Villa vs Crystal Palace (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-12-05T15:00:00Z | Bournemouth vs Hull City (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-12-05T15:00:00Z | Leeds United vs Ipswich Town (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-12-05T15:00:00Z | Manchester United vs Coventry City (eng.premier_league) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |

## Candidates on CURRENT prices (5; RESEARCH_ONLY = analysis, never a bet)

| fixture | contract | side | price | model p [80%] | fee-adj EV | worst case | bet up to | ref p | best | action |
|---|---|---|---|---|---|---|---|---|---|---|
| Bournemouth vs Hull City | Result: home | no | 0.3100 | 0.553 [0.321, 0.771] | +0.229 | +0.072 | 0.38 | - | * | RESEARCH_CANDIDATE |
| Bournemouth vs Hull City | Result: away | yes | 0.1200 | 0.284 [0.115, 0.490] | +0.156 | +0.033 | 0.15 | - |  | RESEARCH_CANDIDATE |
| FC Augsburg vs 1. FC Köln | Result: away | no | 0.7200 | 0.830 [0.659, 0.950] | +0.096 | +0.013 | 0.73 | - | * | RESEARCH_CANDIDATE |
| Bournemouth vs Hull City | Result: draw | yes | 0.1900 | 0.270 [0.183, 0.363] | +0.069 | +0.011 | 0.2 | - |  | RESEARCH_CANDIDATE |
| FC Augsburg vs 1. FC Köln | Result: home | yes | 0.4800 | 0.649 [0.418, 0.859] | +0.151 | +0.005 | 0.48 | - |  | RESEARCH_CANDIDATE |

## Counts

```
action_NO_EDGE: 187
action_NO_QUOTE: 22
action_RESEARCH_CANDIDATE: 5
contract_sides: 214
fixtures: 10
fixtures_model_invalidated: 0
fixtures_model_missing: 0
```

Each input has its own timestamp and freshness (model, kalshi, reference, lineup, context). Recompute at READ time: a price is CURRENT only before its `action_valid_until` (= kalshi.current_until); after that treat it as STALE_PRICE / NO ACTION and run REFRESH SOCCER SLATE. Only action == ACTIONABLE permits a bet (bet_permitted). Every model family is RESEARCH_ONLY, so RESEARCH_CANDIDATE is analysis only. Never pair a probability from this file with a price from another file or another time.
