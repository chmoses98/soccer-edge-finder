# ACTIONABLE SOCCER SLATE (latest state, not evidence)

slate `slate-20261203T143719Z-76a572` · generated 2026-12-03T14:37:19.019906Z · trigger `kalshi_capture:slate_refresh+new_fixtures` · mode `model_refresh_and_reprice`

**Kalshi prices observed 2026-12-03T14:33:50.917834Z (CURRENT at publish; CURRENT until 2026-12-03T14:53:50.917834Z, STALE after 2026-12-03T15:03:50.917834Z).** After that instant every price below is STALE_PRICE / NO ACTION: run REFRESH SOCCER SLATE.

model board generated 2026-12-03T14:37:14.743906Z · simulations this update: 5 · Odds API calls this update: 0 (credits 0) · reprice 0.09s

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

## Candidates on CURRENT prices (2; RESEARCH_ONLY = analysis, never a bet)

| fixture | contract | side | price | model p [80%] | fee-adj EV | worst case | bet up to | ref p | best | action |
|---|---|---|---|---|---|---|---|---|---|---|
| FC Augsburg vs 1. FC Köln | Result: away | no | 0.7200 | 0.830 [0.659, 0.950] | +0.096 | +0.013 | 0.73 | - | * | RESEARCH_CANDIDATE |
| FC Augsburg vs 1. FC Köln | Result: home | yes | 0.4800 | 0.649 [0.418, 0.859] | +0.151 | +0.005 | 0.48 | - |  | RESEARCH_CANDIDATE |

## Counts

```
action_NO_EDGE: 166
action_NO_QUOTE: 22
action_RESEARCH_CANDIDATE: 2
contract_sides: 190
fixtures: 6
fixtures_model_invalidated: 0
fixtures_model_missing: 0
```

Each input has its own timestamp and freshness (model, kalshi, reference, lineup, context). Recompute at READ time: a price is CURRENT only before its `action_valid_until` (= kalshi.current_until); after that treat it as STALE_PRICE / NO ACTION and run REFRESH SOCCER SLATE. Only action == ACTIONABLE permits a bet (bet_permitted). Every model family is RESEARCH_ONLY, so RESEARCH_CANDIDATE is analysis only. Never pair a probability from this file with a price from another file or another time.
