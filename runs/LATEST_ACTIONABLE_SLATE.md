# ACTIONABLE SOCCER SLATE (latest state, not evidence)

slate `slate-20261129T131306Z-ee8373` · generated 2026-11-29T13:13:06.439394Z · trigger `kickoff_chain:T-120` · mode `reprice_only`

**Kalshi prices observed 2026-11-29T13:09:37.336676Z (CURRENT at publish; CURRENT until 2026-11-29T13:29:37.336676Z, STALE after 2026-11-29T13:39:37.336676Z).** After that instant every price below is STALE_PRICE / NO ACTION: run REFRESH SOCCER SLATE.

model board generated 2026-11-29T08:56:44.688293Z · simulations this update: 0 · Odds API calls this update: 0 (credits 0) · reprice 0.24s

**NO BETS** — every model family x market family x horizon is RESEARCH_ONLY: no contract side is bet_permitted; RESEARCH_CANDIDATE rows are shadow analysis only

## Fixtures

| kickoff | fixture | model | lineup | reference | context | priced | no model |
|---|---|---|---|---|---|---|---|
| 2026-11-29T14:00:00Z | AJ Auxerre vs Marseille (fra.ligue_1) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-11-29T14:30:00Z | SC Freiburg vs RB Leipzig (ger.bundesliga) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-11-29T16:15:00Z | Toulouse vs Rennes (fra.ligue_1) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-11-29T16:30:00Z | TSG Hoffenheim vs FC Augsburg (ger.bundesliga) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-11-29T18:30:00Z | Borussia Dortmund vs Bayer Leverkusen (ger.bundesliga) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-11-29T19:00:00Z | Coritiba vs Flamengo (bra.serie_a) | VALID (STALE) | unconfirmed (STALE) | UNAVAILABLE | CURRENT | 14 | 0 |
| 2026-11-29T19:00:00Z | Vitória vs Santos (bra.serie_a) | VALID (STALE) | unconfirmed (STALE) | UNAVAILABLE | CURRENT | 14 | 0 |
| 2026-11-29T19:45:00Z | Lyon vs AS Monaco (fra.ligue_1) | VALID (CURRENT) | unknown (UNAVAILABLE) | UNAVAILABLE | CURRENT | 3 | 0 |
| 2026-11-29T21:30:00Z | Corinthians vs Grêmio (bra.serie_a) | VALID (STALE) | unconfirmed (STALE) | UNAVAILABLE | CURRENT | 14 | 0 |
| 2026-11-29T21:30:00Z | Internacional vs Red Bull Bragantino (bra.serie_a) | VALID (STALE) | unconfirmed (STALE) | UNAVAILABLE | CURRENT | 14 | 0 |
| 2026-11-29T21:30:00Z | Mirassol vs Athletico Paranaense (bra.serie_a) | VALID (STALE) | unconfirmed (STALE) | UNAVAILABLE | CURRENT | 14 | 0 |
| 2026-11-29T22:30:00Z | Atlético Mineiro vs Vasco da Gama (bra.serie_a) | VALID (STALE) | unconfirmed (STALE) | UNAVAILABLE | CURRENT | 14 | 0 |
| 2026-11-30T01:07:00Z | Guadalajara vs Pachuca (mex.liga_mx) | VALID (AGING) | unconfirmed (STALE) | UNAVAILABLE | CURRENT | 14 | 0 |
| 2026-11-30T03:00:00Z | Cruz Azul vs León (mex.liga_mx) | VALID (AGING) | unconfirmed (STALE) | UNAVAILABLE | CURRENT | 79 | 1 |

## Candidates on CURRENT prices (15; RESEARCH_ONLY = analysis, never a bet)

| fixture | contract | side | price | model p [80%] | fee-adj EV | worst case | bet up to | ref p | best | action |
|---|---|---|---|---|---|---|---|---|---|---|
| Cruz Azul vs León | Result: home | yes | 0.5700 | 0.696 [0.552, 0.831] | +0.109 | +0.021 | 0.59 | - | * | RESEARCH_CANDIDATE |
| Cruz Azul vs León | Result: away | no | 0.7900 | 0.869 [0.781, 0.942] | +0.068 | +0.018 | 0.8 | - |  | RESEARCH_CANDIDATE |
| AJ Auxerre vs Marseille | Result: home | yes | 0.2400 | 0.404 [0.196, 0.620] | +0.152 | +0.016 | 0.25 | - | * | RESEARCH_CANDIDATE |
| Cruz Azul vs León | home wins by more than 1.5 | yes | 0.3400 | 0.480 [0.310, 0.658] | +0.125 | +0.012 | 0.35 | - | * | RESEARCH_CANDIDATE |
| Cruz Azul vs León | home wins by more than 2.5 | yes | 0.1600 | 0.285 [0.139, 0.456] | +0.116 | +0.011 | 0.17 | - |  | RESEARCH_CANDIDATE |
| SC Freiburg vs RB Leipzig | Result: home | yes | 0.3700 | 0.536 [0.326, 0.751] | +0.150 | +0.011 | 0.38 | - | * | RESEARCH_CANDIDATE |
| Cruz Azul vs León | away team total over 0.5 | no | 0.3100 | 0.410 [0.289, 0.530] | +0.085 | +0.008 | 0.31 | - | * | RESEARCH_CANDIDATE |
| Guadalajara vs Pachuca | home wins by more than 1.5 | no | 0.6700 | 0.762 [0.627, 0.873] | +0.077 | +0.006 | 0.67 | - | * | RESEARCH_CANDIDATE |
| Guadalajara vs Pachuca | home wins by more than 2.5 | no | 0.8500 | 0.902 [0.817, 0.963] | +0.043 | +0.005 | 0.85 | - |  | RESEARCH_CANDIDATE |
| AJ Auxerre vs Marseille | Result: away | no | 0.5100 | 0.648 [0.432, 0.828] | +0.121 | +0.003 | 0.51 | - |  | RESEARCH_CANDIDATE |
| Cruz Azul vs León | First team to score: away | no | 0.6600 | 0.737 [0.638, 0.832] | +0.062 | +0.002 | 0.66 | - | * | RESEARCH_CANDIDATE |
| Guadalajara vs Pachuca | Total goals over 4.5 | no | 0.8400 | 0.894 [0.804, 0.960] | +0.045 | +0.002 | 0.84 | - | * | RESEARCH_CANDIDATE |
| Cruz Azul vs León | away wins by more than 1.5 | no | 0.9300 | 0.956 [0.916, 0.985] | +0.021 | +0.002 | 0.93 | - |  | RESEARCH_CANDIDATE |
| Cruz Azul vs León | First half: home wins by more than 1.5 | yes | 0.1400 | 0.226 [0.118, 0.342] | +0.078 | +0.002 | 0.14 | - | * | RESEARCH_CANDIDATE |
| Guadalajara vs Pachuca | Total goals over 1.5 | no | 0.2200 | 0.319 [0.188, 0.442] | +0.087 | +0.000 | 0.22 | - |  | RESEARCH_CANDIDATE |

## Counts

```
action_MODEL_STALE: 165
action_NO_EDGE: 184
action_NO_QUOTE: 26
action_RESEARCH_CANDIDATE: 15
contract_sides: 390
fixtures: 14
fixtures_model_invalidated: 0
fixtures_model_missing: 0
```

Each input has its own timestamp and freshness (model, kalshi, reference, lineup, context). Recompute at READ time: a price is CURRENT only before its `action_valid_until` (= kalshi.current_until); after that treat it as STALE_PRICE / NO ACTION and run REFRESH SOCCER SLATE. Only action == ACTIONABLE permits a bet (bet_permitted). Every model family is RESEARCH_ONLY, so RESEARCH_CANDIDATE is analysis only. Never pair a probability from this file with a price from another file or another time.
