# RUN SOCCER — 2026-12-06
Run `run-20261206T052839Z-0951f6` generated 2026-12-06T05:28:45.295134Z · filters: {'leagues': [], 'games': ['fx:arg.primera:2026:arg.rosario_central:arg.boca_juniors', 'fx:eng.premier_league:2026-27:eng.everton:eng.fulham', 'fx:eng.premier_league:2026-27:eng.newcastle:eng.sunderland', 'fx:eng.premier_league:2026-27:eng.tottenham:eng.arsenal', 'fx:esp.la_liga:2026-27:esp.athletic_bilbao:esp.real_madrid', 'fx:esp.la_liga:2026-27:esp.atletico_madrid:esp.real_betis', 'fx:esp.la_liga:2026-27:esp.getafe:esp.valencia', 'fx:esp.la_liga:2026-27:esp.osasuna:esp.elche', 'fx:esp.la_liga:2026-27:esp.sevilla:esp.malaga', 'fx:fra.ligue_1:2026-27:fra.marseille:fra.nice', 'fx:fra.ligue_1:2026-27:fra.rennes:fra.brest', 'fx:fra.ligue_1:2026-27:fra.troyes:fra.lyon', 'fx:ger.bundesliga:2026-27:ger.elversberg:ger.stuttgart', 'fx:ger.bundesliga:2026-27:ger.schalke:ger.dortmund', 'fx:ita.serie_a:2026-27:ita.fiorentina:ita.cagliari', 'fx:ita.serie_a:2026-27:ita.genoa:ita.torino', 'fx:ita.serie_a:2026-27:ita.juventus:ita.udinese', 'fx:ita.serie_a:2026-27:ita.lazio:ita.atalanta', 'fx:ita.serie_a:2026-27:ita.milan:ita.parma', 'fx:ita.serie_a:2026-27:ita.venezia:ita.sassuolo'], 'window_hours': 40, 'confirmed_lineups_only': False}

## Coverage
- contracts discovered: **4316** (discovery complete: True)
- contracts evaluated: 33 · excluded mechanically: 1327 · unsupported/unknown: 2956
- **unaccounted contracts: 0**
- by disposition: priced=33, started=24, ambiguous_ownership=12, unknown_family=91, unsupported_family=2865, unmapped_event=706, unmapped_team=48, no_fixture=18, filtered_by_operator=519
- competitions discovered: AFCCL2, ARGNACB, ARGPREMDIV, AUTBUNDES, BELCHALL, BELGIANPL, BOTOLA, BRASILEIRO, BULFL, BUNDESLIGA, CONCACAFGC, CONCACAFNL, COPAAMERICA, COPADELREY, COPADOBRASIL, DENSUPERLIGA, DFBPOKAL, DIMAYOR, EFL, EFLCHAMPIONSHIP, EFLL1, EFLTROPHY, EKSTRAKLASA, ENGNL, EPL, EREDIVISIE, FA, HUNNB1, INDSL, INTLFRIENDLY, ISRNL, KNVB, LALIGA, LALIGA2, LIGAF, LIGAMX, LIGAMX2H, LIGAMXW, LIGAPORTUGAL, LIGAPORTUGAL2, LIGUE1, MLS, MLS2H, MLSEAST, MLSWEST, PERLIGA1, PREMIERLEAGUE, ROML1, SAPSL, SERIEA, SOCCER, SUPERLIG, SVK1L, TACAPORT, THAIL1, UCL, UCLLEAGUE, UECL, UEFAEURO, UEFANL, UEL, UKRPL, URYPD, VENFUTVE, WC, WCW

## Freshness
- as_of: 2026-12-06T05:28:39.103431Z; market_observed_at: 2026-12-06T05:24:57.623110Z; fixtures_observed_at: 2026-12-06T05:28:35.524491Z; results_observed_at: 2026-12-06T05:28:28.759744Z; model_fitted_at: 2026-12-06T05:28:35.806678Z; temporal_guard: {'decision_time': '2026-12-06T05:28:39.103431Z', 'checked': {'fixtures': 1, 'market_snapshots': 2, 'reference_odds': 1, 'results': 15}, 'latest_observed_at': {'fixtures': '2026-12-06T05:28:35.524491Z', 'market_snapshots': '2026-12-06T05:28:27.961477Z', 'reference_odds': '2026-12-06T05:28:37.118730Z', 'results': '2026-12-06T05:28:36.791608Z'}, 'violations': [], 'ok': True}
- no freshness violations

## Recommendations
**NO BETS** — no contract met the robust-edge bar under an authority level that permits recommendations.

## Shadow / research-only expressions (6)
These pass the robust-edge bar but their model family is RESEARCH_ONLY or SHADOW. They are NOT recommendations.
- AC Milan vs Parma · Result: home · NO @ 0.2100 · fair 44.7% [25.5%–62.6%] · edge +22.5% · P(+) 94% · RESEARCH_ONLY · `KXSERIEAGAME-26DEC06ACMPAR-ACM`
- Athletic Club vs Real Madrid · Result: away · NO @ 0.3700 · fair 58.0% [39.2%–76.0%] · edge +19.3% · P(+) 91% · RESEARCH_ONLY · `KXLALIGAGAME-26DEC06ATHRMA-RMA`
- Fiorentina vs Cagliari · Result: home · NO @ 0.4400 · fair 62.2% [43.3%–78.0%] · edge +16.5% · P(+) 87% · RESEARCH_ONLY · `KXSERIEAGAME-26DEC07FIOCAG-FIO`
- AC Milan vs Parma · Result: away · YES @ 0.0700 · fair 19.1% [8.3%–31.7%] · edge +11.7% · P(+) 92% · RESEARCH_ONLY · `KXSERIEAGAME-26DEC06ACMPAR-PAR`
- Venezia vs Sassuolo · Result: away · YES @ 0.2900 · fair 49.3% [26.0%–74.0%] · edge +18.8% · P(+) 84% · RESEARCH_ONLY · `KXSERIEAGAME-26DEC07VENSAS-SAS`
- Fiorentina vs Cagliari · Result: away · YES @ 0.1900 · fair 34.2% [18.2%–50.8%] · edge +14.1% · P(+) 86% · RESEARCH_ONLY · `KXSERIEAGAME-26DEC07FIOCAG-CAG`

## Expressions removed by the reducer (3)
- `KXSERIEAGAME-26DEC07VENSAS-VEN` no: dominated by KXSERIEAGAME-26DEC07VENSAS-SAS/yes (corr +0.62)
- `KXSERIEAGAME-26DEC06ACMPAR-TIE` yes: dominated by KXSERIEAGAME-26DEC06ACMPAR-ACM/no (corr +0.66)
- `KXLALIGAGAME-26DEC06ATHRMA-ATH` yes: dominated by KXLALIGAGAME-26DEC06ATHRMA-RMA/no (corr +0.61)

## Events
- Venezia vs Sassuolo (Serie A) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.28-1.82 · 1X2 28%/22%/49%
- Fiorentina vs Cagliari (Serie A) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.17-1.09 · 1X2 38%/28%/34%
- Genoa vs Torino (Serie A) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.37-1.13 · 1X2 42%/26%/32%
- Lazio vs Atalanta (Serie A) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.26-0.95 · 1X2 43%/28%/29%
- Juventus vs Udinese (Serie A) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.71-0.93 · 1X2 55%/23%/22%
- AC Milan vs Parma (Serie A) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.57-0.75 · 1X2 55%/26%/19%
- Sevilla vs Málaga (La Liga) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.79-0.75 · 1X2 60%/23%/17%
- Osasuna vs Elche (La Liga) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.66-1.25 · 1X2 46%/24%/30%
- Athletic Club vs Real Madrid (La Liga) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.30-1.50 · 1X2 33%/24%/42%
- Getafe vs Valencia (La Liga) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.22-0.78 · 1X2 46%/30%/24%
- Atlético Madrid vs Real Betis (La Liga) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.74-1.02 · 1X2 53%/24%/23%
