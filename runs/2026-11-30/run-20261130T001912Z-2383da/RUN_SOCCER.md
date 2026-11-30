# RUN SOCCER — 2026-11-30
Run `run-20261130T001912Z-2383da` generated 2026-11-30T00:19:43.147707Z · filters: {'leagues': [], 'games': [], 'window_hours': 48, 'confirmed_lineups_only': False}

## Coverage
- contracts discovered: **6897** (discovery complete: True)
- contracts evaluated: 162 · excluded mechanically: 3598 · unsupported/unknown: 3137
- **unaccounted contracts: 0**
- by disposition: priced=162, started=278, ambiguous_ownership=60, unknown_family=188, unsupported_family=2949, unmapped_event=1186, unmapped_team=413, no_fixture=526, out_of_window=1133, unpriceable=2
- competitions discovered: AFCCL, AFCCL2, ALEAGUE, APFDDH, ARGPREMDIV, BELGIANPL, BOLPDIV, BOTOLA, BRASILEIRO, BULFL, BUNDESLIGA, CHLLDP, CONCACAFGC, CONCACAFNL, CONMEBOLLIB, COPAAMERICA, COPADELREY, COPADOBRASIL, COPPAITALIA, CZEFL, CZEFNL, DENSUPERLIGA, DFBPOKAL, DIMAYOR, ECULP, EERSTEDIV, EFL, EFLCHAMPIONSHIP, EFLL1, EFLL2, EKSTRAKLASA, ELITESERIEN, ENGNL, EPL, EPL2H, EREDIVISIE, FA, FIFAW, GRECUP, HNL, HUNNB1, INDSL, ISRNL, ISRPL, JLEAGUE, K2LEAGUE, KLEAGUE, KNVB, KNVBCUP, LALIGA, LALIGA2, LALIGA2H, LIGAMX, LIGAMX2H, LIGAPORTUGAL, LIGAPORTUGAL2, LIGUE1, MLS, MLSEAST, MLSWEST, PERLIGA1, PREMIERLEAGUE, QSTARS, ROML1, SAPSL, SAUDIPL, SCOCHAMP, SCOTTISHPREM, SERIEA, SERIEA2H, SERIEB, SERIEC, SOCCER, SRBCUP, SRBSL, SUPERLIG, SVKCUP, SVNPL, TACAPORT, THAIL1, TWEEDEDIV, UAEPL, UCL, UCLLEAGUE, UECL, UEFAEURO, UEFANL, UEL, UKRPL, URYPD, USL, VENFUTVE, WC, WCW

## Freshness
- as_of: 2026-11-30T00:19:12.982455Z; market_observed_at: 2026-11-30T00:03:28.733976Z; fixtures_observed_at: 2026-11-30T00:03:27.240132Z; results_observed_at: 2026-11-30T00:03:19.549188Z; model_fitted_at: 2026-11-30T00:03:27.596066Z; temporal_guard: {'decision_time': '2026-11-30T00:19:12.982455Z', 'checked': {'fixtures': 1, 'market_snapshots': 2, 'reference_odds': 1, 'results': 15}, 'latest_observed_at': {'fixtures': '2026-11-30T00:03:27.240132Z', 'market_snapshots': '2026-11-30T00:19:11.283570Z', 'reference_odds': '2026-11-30T00:19:11.466262Z', 'results': '2026-11-30T00:03:28.725658Z'}, 'violations': [], 'ok': True}
- no freshness violations

## Recommendations
**NO BETS** — no contract met the robust-edge bar under an authority level that permits recommendations.

## Shadow / research-only expressions (9)
These pass the robust-edge bar but their model family is RESEARCH_ONLY or SHADOW. They are NOT recommendations.
- Cruz Azul vs León · match_winner_2way · NO @ 0.0200 · fair 31.1% [15.8%–47.2%] · edge +29.0% · P(+) 100% · RESEARCH_ONLY · `KXLIGAMXADVANCE-26NOV29CRALEO-CRA`
- Guadalajara vs Pachuca · match_winner_2way · NO @ 0.5900 · fair 73.4% [60.8%–86.2%] · edge +12.7% · P(+) 90% · RESEARCH_ONLY · `KXLIGAMXADVANCE-26NOV29CDGPAC-PAC`
- Cruz Azul vs León · match_winner_2way · YES @ 0.0300 · fair 13.5% [4.9%–24.1%] · edge +10.3% · P(+) 96% · RESEARCH_ONLY · `KXLIGAMXADVANCE-26NOV29CRALEO-LEO`
- Guadalajara vs Pachuca · home team total over 1.5 · NO @ 0.4500 · fair 59.5% [43.7%–75.1%] · edge +12.8% · P(+) 85% · RESEARCH_ONLY · `KXLIGAMXTEAMTOTAL-26NOV29CDGPAC-CDG2`
- Cruz Azul vs León · away wins by more than 1.5 · NO @ 0.9200 · fair 95.4% [91.6%–98.3%] · edge +2.9% · P(+) 86% · RESEARCH_ONLY · `KXLIGAMXSPREAD-26NOV29CRALEO-LEO2`
- Cruz Azul vs León · Exact score 3-0 (home-away) · YES @ 0.0500 · fair 8.0% [5.1%–10.8%] · edge +2.6% · P(+) 87% · RESEARCH_ONLY · `KXLIGAMXSCORE-26NOV29CRALEO-CRA3LEO0`
- Cruz Azul vs León · First-half exact score 2-0 (home-away) · YES @ 0.0800 · fair 12.8% [6.9%–19.1%] · edge +4.2% · P(+) 81% · RESEARCH_ONLY · `KXLIGAMX1HSCORE-26NOV29CRALEO-CRA2LEO0`
- Guadalajara vs Pachuca · First-half result: home · NO @ 0.5700 · fair 66.5% [54.8%–77.2%] · edge +7.8% · P(+) 82% · RESEARCH_ONLY · `KXLIGAMX1H-26NOV29CDGPAC-CDG`
- Cruz Azul vs León · Second-half result: home · YES @ 0.4500 · fair 56.6% [41.8%–71.2%] · edge +9.8% · P(+) 81% · RESEARCH_ONLY · `KXLIGAMX2H-26NOV29CRALEO-CRA`

## Expressions removed by the reducer (14)
- `KXLIGAMXSPREAD-26NOV29CRALEO-CRA2` yes: opposes KXLIGAMXADVANCE-26NOV29CRALEO-CRA/no in the same fixture (corr -0.63)
- `KXLIGAMXGAME-26NOV29CRALEO-CRA` yes: opposes KXLIGAMXADVANCE-26NOV29CRALEO-CRA/no in the same fixture (corr -1.00)
- `KXLIGAMXTEAMTOTAL-26NOV29CRALEO-CRA3` yes: opposes KXLIGAMXADVANCE-26NOV29CRALEO-CRA/no in the same fixture (corr -0.50)
- `KXLIGAMXSPREAD-26NOV29CRALEO-CRA3` yes: opposes KXLIGAMXADVANCE-26NOV29CRALEO-CRA/no in the same fixture (corr -0.41)
- `KXLIGAMXTEAMTOTAL-26NOV29CRALEO-CRA2` yes: opposes KXLIGAMXADVANCE-26NOV29CRALEO-CRA/no in the same fixture (corr -0.62)
- `KXLIGAMXGAME-26NOV29CRALEO-TIE` no: opposes KXLIGAMXADVANCE-26NOV29CRALEO-CRA/no in the same fixture (corr -0.69)
- `KXLIGAMXGAME-26NOV29CRALEO-LEO` no: opposes KXLIGAMXADVANCE-26NOV29CRALEO-LEO/yes in the same fixture (corr -1.00)
- `KXLIGAMXTEAMTOTAL-26NOV29CDGPAC-CDG3` no: dominated by KXLIGAMXTEAMTOTAL-26NOV29CDGPAC-CDG2/no (corr +0.56)
- `KXLIGAMXTEAMTOTAL-26NOV29CDGPAC-CDG1` no: dominated by KXLIGAMXTEAMTOTAL-26NOV29CDGPAC-CDG2/no (corr +0.49)
- `KXLIGAMXADVANCE-26NOV29CDGPAC-CDG` no: dominated by KXLIGAMXTEAMTOTAL-26NOV29CDGPAC-CDG2/no (corr +0.60)
- `KXLIGAMXSPREAD-26NOV29CDGPAC-CDG2` no: dominated by KXLIGAMXTEAMTOTAL-26NOV29CDGPAC-CDG2/no (corr +0.66)
- `KXLIGAMXGAME-26NOV29CDGPAC-CDG` no: dominated by KXLIGAMXTEAMTOTAL-26NOV29CDGPAC-CDG2/no (corr +0.60)
- `KXLIGAMXSPREAD-26NOV29CDGPAC-CDG3` no: dominated by KXLIGAMXTEAMTOTAL-26NOV29CDGPAC-CDG2/no (corr +0.39)
- `KXLIGAMXFTTS-26NOV29CDGPAC-CDG` no: dominated by KXLIGAMXTEAMTOTAL-26NOV29CDGPAC-CDG2/no (corr +0.41)

## Events
- Cruz Azul vs León (Liga MX) 2026-11-30T03:00:00Z · markets 81/82 evaluated · lineups unknown · xG 2.41-0.93 · 1X2 69%/18%/14%
- Guadalajara vs Pachuca (Liga MX) 2026-11-30T01:07:00Z · markets 81/82 evaluated · lineups unknown · xG 1.41-0.99 · 1X2 46%/27%/27%
