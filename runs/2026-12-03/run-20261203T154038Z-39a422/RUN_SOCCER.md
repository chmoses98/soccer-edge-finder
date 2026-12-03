# RUN SOCCER — 2026-12-03
Run `run-20261203T154038Z-39a422` generated 2026-12-03T15:40:43.898872Z · filters: {'leagues': [], 'games': ['fx:eng.premier_league:2026-27:eng.aston_villa:eng.crystal_palace', 'fx:eng.premier_league:2026-27:eng.bournemouth:eng.hull', 'fx:eng.premier_league:2026-27:eng.chelsea:eng.liverpool', 'fx:eng.premier_league:2026-27:eng.leeds:eng.ipswich', 'fx:eng.premier_league:2026-27:eng.man_united:eng.coventry', 'fx:eng.premier_league:2026-27:eng.tottenham:eng.fulham', 'fx:esp.la_liga:2026-27:esp.alaves:esp.espanyol', 'fx:esp.la_liga:2026-27:esp.racing_santander:esp.deportivo', 'fx:esp.la_liga:2026-27:esp.rayo_vallecano:esp.levante', 'fx:fra.ligue_1:2026-27:fra.toulouse:fra.psg', 'fx:ger.bundesliga:2026-27:ger.augsburg:ger.koln', 'fx:ger.bundesliga:2026-27:ger.bayern:ger.paderborn', 'fx:ger.bundesliga:2026-27:ger.freiburg:ger.hoffenheim', 'fx:ger.bundesliga:2026-27:ger.leipzig:ger.mainz', 'fx:ger.bundesliga:2026-27:ger.leverkusen:ger.gladbach', 'fx:ger.bundesliga:2026-27:ger.union_berlin:ger.hamburg', 'fx:ita.serie_a:2026-27:ita.bologna:ita.roma', 'fx:ita.serie_a:2026-27:ita.monza:ita.como'], 'window_hours': 49, 'confirmed_lineups_only': False}

## Coverage
- contracts discovered: **3990** (discovery complete: True)
- contracts evaluated: 36 · excluded mechanically: 998 · unsupported/unknown: 2956
- **unaccounted contracts: 0**
- by disposition: priced=36, started=3, unknown_family=91, unsupported_family=2865, unmapped_event=571, unmapped_team=18, no_fixture=18, out_of_window=9, filtered_by_operator=379
- competitions discovered: APFDDH, ARGNACB, ARGPREMDIV, AUTBUNDES, BELCHALL, BELGIANPL, BOTOLA, BRASILEIRO, BULFL, BUNDESLIGA, CONCACAFGC, CONCACAFNL, COPAAMERICA, COPADELREY, COPADOBRASIL, DENSUPERLIGA, DFBPOKAL, DIMAYOR, EFL, EFLCHAMPIONSHIP, EFLL1, EFLL2, EKSTRAKLASA, ENGNL, EPL, EREDIVISIE, FA, FIFAW, HUNNB1, INDSL, INTLFRIENDLY, ISRNL, KNVB, LALIGA, LALIGA2, LIGAMX, LIGAMX2H, LIGAPORTUGAL, LIGAPORTUGAL2, LIGUE1, MLS, MLSEAST, MLSWEST, PERLIGA1, PREMIERLEAGUE, QSTARS, ROML1, SAPSL, SCOCHAMP, SERIEA, SOCCER, SUPERLIG, SVK1L, SVKCUP, TACAPORT, THAIL1, UCL, UCLLEAGUE, UECL, UEFAEURO, UEFANL, UEL, UKRPL, URYPD, USLSLW, VENFUTVE, WC, WCW

## Freshness
- as_of: 2026-12-03T15:40:38.052497Z; market_observed_at: 2026-12-03T15:37:10.547224Z; fixtures_observed_at: 2026-12-03T15:40:35.482110Z; results_observed_at: 2026-12-03T15:40:30.041731Z; model_fitted_at: 2026-12-03T15:40:35.719315Z; temporal_guard: {'decision_time': '2026-12-03T15:40:38.052497Z', 'checked': {'fixtures': 1, 'market_snapshots': 2, 'reference_odds': 1, 'results': 15}, 'latest_observed_at': {'fixtures': '2026-12-03T15:40:35.482110Z', 'market_snapshots': '2026-12-03T15:40:29.416348Z', 'reference_odds': '2026-12-03T15:40:37.228389Z', 'results': '2026-12-03T15:40:36.957256Z'}, 'violations': [], 'ok': True}
- no freshness violations

## Recommendations
**NO BETS** — no contract met the robust-edge bar under an authority level that permits recommendations.

## Shadow / research-only expressions (5)
These pass the robust-edge bar but their model family is RESEARCH_ONLY or SHADOW. They are NOT recommendations.
- Bournemouth vs Hull City · Result: home · NO @ 0.3100 · fair 55.3% [32.1%–77.1%] · edge +22.9% · P(+) 90% · RESEARCH_ONLY · `KXEPLGAME-26DEC05BOUHUL-BOU`
- Toulouse vs Paris Saint-Germain · Result: away · NO @ 0.3400 · fair 55.1% [33.7%–75.6%] · edge +19.6% · P(+) 88% · RESEARCH_ONLY · `KXLIGUE1GAME-26DEC04TFCPSG-PSG`
- Bournemouth vs Hull City · Result: away · YES @ 0.1200 · fair 28.4% [11.5%–49.0%] · edge +15.6% · P(+) 88% · RESEARCH_ONLY · `KXEPLGAME-26DEC05BOUHUL-HUL`
- FC Augsburg vs 1. FC Köln · Result: away · NO @ 0.7200 · fair 83.0% [65.9%–95.0%] · edge +9.6% · P(+) 82% · RESEARCH_ONLY · `KXBUNDESLIGAGAME-26DEC05FCAKOE-KOE`
- Bournemouth vs Hull City · Result: draw · YES @ 0.1900 · fair 27.0% [18.3%–36.3%] · edge +6.9% · P(+) 84% · RESEARCH_ONLY · `KXEPLGAME-26DEC05BOUHUL-TIE`

## Expressions removed by the reducer (2)
- `KXLIGUE1GAME-26DEC04TFCPSG-TFC` yes: dominated by KXLIGUE1GAME-26DEC04TFCPSG-PSG/no (corr +0.61)
- `KXBUNDESLIGAGAME-26DEC05FCAKOE-FCA` yes: redundant with KXBUNDESLIGAGAME-26DEC05FCAKOE-KOE/no (corr +0.62); best expression kept

## Events
- Bournemouth vs Hull City (Premier League) 2026-12-05T15:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.40-1.01 · 1X2 45%/27%/28%
- Aston Villa vs Crystal Palace (Premier League) 2026-12-05T15:00:00Z · markets 3/3 evaluated · lineups unknown · xG 2.04-1.13 · 1X2 56%/21%/23%
- Chelsea vs Liverpool (Premier League) 2026-12-05T15:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.66-1.48 · 1X2 42%/23%/35%
- Leeds United vs Ipswich Town (Premier League) 2026-12-05T15:00:00Z · markets 3/3 evaluated · lineups unknown · xG 2.04-0.92 · 1X2 61%/21%/18%
- Manchester United vs Coventry City (Premier League) 2026-12-05T15:00:00Z · markets 3/3 evaluated · lineups unknown · xG 2.07-0.69 · 1X2 66%/21%/13%
- Toulouse vs Paris Saint-Germain (Ligue 1) 2026-12-05T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.29-1.62 · 1X2 31%/24%/45%
- RB Leipzig vs Mainz 05 (Bundesliga) 2026-12-05T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 2.04-1.05 · 1X2 58%/21%/21%
- Bayer Leverkusen vs Borussia Mönchengladbach (Bundesliga) 2026-12-05T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 2.86-0.89 · 1X2 75%/14%/11%
- SC Freiburg vs TSG Hoffenheim (Bundesliga) 2026-12-05T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 2.40-1.14 · 1X2 63%/18%/19%
- FC Augsburg vs 1. FC Köln (Bundesliga) 2026-12-05T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 2.42-1.05 · 1X2 65%/18%/17%
- Union Berlin vs Hamburger SV (Bundesliga) 2026-12-05T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.88-1.12 · 1X2 53%/23%/24%
- Bayern Munich vs SC Paderborn 07 (Bundesliga) 2026-12-05T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 2.81-0.63 · 1X2 78%/14%/8%
