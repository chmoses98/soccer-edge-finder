# RUN SOCCER — 2026-12-05
Run `run-20261205T235558Z-c66e47` generated 2026-12-05T23:56:04.530158Z · filters: {'leagues': [], 'games': ['fx:arg.primera:2026:arg.rosario_central:arg.boca_juniors', 'fx:eng.premier_league:2026-27:eng.everton:eng.fulham', 'fx:eng.premier_league:2026-27:eng.newcastle:eng.sunderland', 'fx:eng.premier_league:2026-27:eng.tottenham:eng.arsenal', 'fx:esp.la_liga:2026-27:esp.athletic_bilbao:esp.real_madrid', 'fx:esp.la_liga:2026-27:esp.atletico_madrid:esp.real_betis', 'fx:esp.la_liga:2026-27:esp.getafe:esp.valencia', 'fx:esp.la_liga:2026-27:esp.osasuna:esp.elche', 'fx:esp.la_liga:2026-27:esp.sevilla:esp.malaga', 'fx:fra.ligue_1:2026-27:fra.marseille:fra.nice', 'fx:fra.ligue_1:2026-27:fra.rennes:fra.brest', 'fx:fra.ligue_1:2026-27:fra.troyes:fra.lyon', 'fx:ger.bundesliga:2026-27:ger.elversberg:ger.stuttgart', 'fx:ger.bundesliga:2026-27:ger.schalke:ger.dortmund', 'fx:ita.serie_a:2026-27:ita.fiorentina:ita.cagliari', 'fx:ita.serie_a:2026-27:ita.genoa:ita.torino', 'fx:ita.serie_a:2026-27:ita.juventus:ita.udinese', 'fx:ita.serie_a:2026-27:ita.lazio:ita.atalanta', 'fx:ita.serie_a:2026-27:ita.milan:ita.parma', 'fx:ita.serie_a:2026-27:ita.venezia:ita.sassuolo'], 'window_hours': 46, 'confirmed_lineups_only': False}

## Coverage
- contracts discovered: **4416** (discovery complete: True)
- contracts evaluated: 33 · excluded mechanically: 1427 · unsupported/unknown: 2956
- **unaccounted contracts: 0**
- by disposition: priced=33, started=24, ambiguous_ownership=12, unknown_family=91, unsupported_family=2865, unmapped_event=698, unmapped_team=48, no_fixture=18, filtered_by_operator=627
- competitions discovered: AFCCL2, ARGNACB, ARGPREMDIV, AUTBUNDES, BELCHALL, BELGIANPL, BOTOLA, BRASILEIRO, BULFL, BUNDESLIGA, CONCACAFGC, CONCACAFNL, COPAAMERICA, COPADELREY, COPADOBRASIL, DENSUPERLIGA, DFBPOKAL, DIMAYOR, EFL, EFLCHAMPIONSHIP, EFLL1, EFLTROPHY, EKSTRAKLASA, ENGNL, EPL, EREDIVISIE, FA, HUNNB1, INDSL, INTLFRIENDLY, ISRNL, KNVB, LALIGA, LALIGA2, LIGAF, LIGAMX, LIGAMX2H, LIGAPORTUGAL, LIGAPORTUGAL2, LIGUE1, MLS, MLS2H, MLSEAST, MLSWEST, PERLIGA1, PREMIERLEAGUE, ROML1, SAPSL, SERIEA, SOCCER, SUPERLIG, SVK1L, TACAPORT, THAIL1, UCL, UCLLEAGUE, UECL, UEFAEURO, UEFANL, UEL, UKRPL, URYPD, VENFUTVE, WC, WCW

## Freshness
- as_of: 2026-12-05T23:55:58.754148Z; market_observed_at: 2026-12-05T23:52:19.740756Z; fixtures_observed_at: 2026-12-05T23:55:56.311730Z; results_observed_at: 2026-12-05T23:55:49.624354Z; model_fitted_at: 2026-12-05T23:55:56.511324Z; temporal_guard: {'decision_time': '2026-12-05T23:55:58.754148Z', 'checked': {'fixtures': 1, 'market_snapshots': 2, 'reference_odds': 1, 'results': 15}, 'latest_observed_at': {'fixtures': '2026-12-05T23:55:56.311730Z', 'market_snapshots': '2026-12-05T23:55:48.986691Z', 'reference_odds': '2026-12-05T23:55:57.768758Z', 'results': '2026-12-05T23:55:57.613766Z'}, 'violations': [], 'ok': True}
- no freshness violations

## Recommendations
**NO BETS** — no contract met the robust-edge bar under an authority level that permits recommendations.

## Shadow / research-only expressions (6)
These pass the robust-edge bar but their model family is RESEARCH_ONLY or SHADOW. They are NOT recommendations.
- AC Milan vs Parma · Result: home · NO @ 0.2200 · fair 44.6% [25.4%–62.7%] · edge +21.4% · P(+) 93% · RESEARCH_ONLY · `KXSERIEAGAME-26DEC06ACMPAR-ACM`
- Athletic Club vs Real Madrid · Result: away · NO @ 0.3700 · fair 57.9% [39.2%–76.1%] · edge +19.3% · P(+) 91% · RESEARCH_ONLY · `KXLALIGAGAME-26DEC06ATHRMA-RMA`
- Fiorentina vs Cagliari · Result: home · NO @ 0.4400 · fair 62.2% [43.2%–77.9%] · edge +16.5% · P(+) 87% · RESEARCH_ONLY · `KXSERIEAGAME-26DEC07FIOCAG-FIO`
- AC Milan vs Parma · Result: away · YES @ 0.0700 · fair 19.1% [8.3%–31.7%] · edge +11.7% · P(+) 92% · RESEARCH_ONLY · `KXSERIEAGAME-26DEC06ACMPAR-PAR`
- Venezia vs Sassuolo · Result: away · YES @ 0.2900 · fair 49.4% [26.2%–74.0%] · edge +18.9% · P(+) 84% · RESEARCH_ONLY · `KXSERIEAGAME-26DEC07VENSAS-SAS`
- Fiorentina vs Cagliari · Result: away · YES @ 0.2000 · fair 34.2% [18.1%–50.9%] · edge +13.1% · P(+) 83% · RESEARCH_ONLY · `KXSERIEAGAME-26DEC07FIOCAG-CAG`

## Expressions removed by the reducer (3)
- `KXLALIGAGAME-26DEC06ATHRMA-ATH` yes: dominated by KXLALIGAGAME-26DEC06ATHRMA-RMA/no (corr +0.61)
- `KXSERIEAGAME-26DEC07VENSAS-VEN` no: dominated by KXSERIEAGAME-26DEC07VENSAS-SAS/yes (corr +0.62)
- `KXSERIEAGAME-26DEC06ACMPAR-TIE` yes: dominated by KXSERIEAGAME-26DEC06ACMPAR-ACM/no (corr +0.66)

## Events
- Sevilla vs Málaga (La Liga) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.79-0.75 · 1X2 60%/23%/17%
- Osasuna vs Elche (La Liga) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.66-1.25 · 1X2 46%/24%/30%
- Athletic Club vs Real Madrid (La Liga) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.30-1.50 · 1X2 33%/24%/42%
- Getafe vs Valencia (La Liga) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.22-0.77 · 1X2 46%/30%/24%
- Atlético Madrid vs Real Betis (La Liga) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.74-1.02 · 1X2 53%/24%/23%
- Venezia vs Sassuolo (Serie A) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.27-1.82 · 1X2 28%/22%/49%
- Fiorentina vs Cagliari (Serie A) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.17-1.09 · 1X2 38%/28%/34%
- Genoa vs Torino (Serie A) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.37-1.13 · 1X2 42%/26%/32%
- Lazio vs Atalanta (Serie A) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.26-0.95 · 1X2 43%/28%/29%
- Juventus vs Udinese (Serie A) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.72-0.92 · 1X2 55%/23%/22%
- AC Milan vs Parma (Serie A) 2026-12-06T12:00:00Z · markets 3/3 evaluated · lineups unknown · xG 1.57-0.75 · 1X2 56%/26%/19%
