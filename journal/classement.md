# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-27 23:55 UTC (35 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 11 | Cassure ouverture Londres | tendance | 54 | 1,5 | 50 % | 0,287 | 0,198 | 1,1 | 10,7 | 3,5 | 535 | 0,17 |
| 17 | Cassure avec volume | tendance | 52 | 1,5 | 46 % | 0,279 | 0,195 | 1,0 | 10,1 | 3,6 | 507 | 0,14 |
| 6 | Ichimoku nuage | tendance | 131 | 3,7 | 45 % | 0,212 | 0,127 | 1,1 | 16,6 | -0,2 | 829 | 0,16 |
| 13 | Cassure de la veille | tendance | 39 | 1,1 | 44 % | 0,178 | 0,110 | 0,5 | 4,3 | 0,3 | 215 | 0,06 |
| 2 | Repli sur EMA 50 | tendance | 112 | 3,2 | 46 % | 0,179 | 0,092 | 0,7 | 10,3 | -4,4 | 513 | 0,09 |
| 15 | Compression Bollinger | tendance | 71 | 2,0 | 41 % | 0,152 | 0,046 | 0,3 | 3,3 | -7,9 | 165 | 0,04 |
| 1 | EMA 9/21 | tendance | 122 | 3,5 | 42 % | 0,125 | 0,041 | 0,3 | 5,0 | -10,4 | 250 | 0,04 |
| 4 | Supertrend 10x3 | tendance | 127 | 3,6 | 39 % | 0,118 | 0,033 | 0,3 | 4,2 | -12,0 | 209 | 0,04 |
| 9 | Heikin-Ashi | tendance | 276 | 7,9 | 42 % | 0,095 | 0,012 | 0,2 | 3,4 | -30,9 | 172 | 0,03 |
| 12 | Cassure ouverture New York | tendance | 51 | 1,5 | 41 % | 0,063 | 0,007 | 0,0 | 0,4 | -4,0 | 18 | 0,02 |
| 5 | Donchian 48 | tendance | 147 | 4,2 | 43 % | 0,076 | -0,004 | -0,0 | -0,6 | -18,3 | -29 | 0,02 |
| 0 | Témoin hasard | tendance | 76 | 2,2 | 42 % | 0,073 | -0,012 | -0,1 | -0,9 | -10,6 | -46 | 0,02 |
| 3 | MACD 12-26-9 | tendance | 204 | 5,8 | 44 % | 0,067 | -0,013 | -0,1 | -2,6 | -26,8 | -128 | 0,01 |
| 27 | Avalement | retour | 48 | 1,4 | 58 % | 0,063 | -0,026 | -0,2 | -1,3 | -7,7 | -63 | 0,01 |
| 16 | Momentum ROC 12 | tendance | 228 | 6,5 | 41 % | 0,045 | -0,038 | -0,5 | -8,6 | -36,9 | -430 | 0,01 |
| 19 | RSI 2 Connors | retour | 184 | 5,3 | 58 % | 0,039 | -0,045 | -0,7 | -8,3 | -31,7 | -417 | 0,00 |
| 18 | RSI 14 | retour | 117 | 3,3 | 56 % | 0,008 | -0,064 | -0,8 | -7,5 | -20,1 | -375 | 0,00 |
| 8 | Parabolic SAR | tendance | 225 | 6,4 | 40 % | 0,012 | -0,069 | -0,8 | -15,6 | -42,9 | -778 | 0,00 |
| 7 | ADX/DI 14 | tendance | 42 | 1,2 | 43 % | 0,008 | -0,072 | -0,4 | -3,0 | -8,0 | -151 | 0,01 |
| 26 | MFI 14 | retour | 64 | 1,8 | 55 % | -0,001 | -0,083 | -0,8 | -5,3 | -13,2 | -266 | 0,00 |
| 24 | VWAP 2 écarts-types | retour | 131 | 3,7 | 56 % | -0,008 | -0,092 | -1,2 | -12,1 | -28,8 | -605 | 0,00 |
| 14 | Keltner 20x2 | tendance | 156 | 4,5 | 38 % | -0,017 | -0,102 | -1,0 | -15,9 | -35,6 | -794 | 0,00 |
| 20 | Retour Bollinger | retour | 244 | 7,0 | 55 % | -0,026 | -0,108 | -2,0 | -26,5 | -56,7 | -1323 | 0,00 |
| 25 | Z-score 50 | retour | 167 | 4,8 | 54 % | -0,031 | -0,115 | -1,8 | -19,2 | -40,2 | -960 | 0,00 |
| 23 | Williams %R 14 | retour | 432 | 12,3 | 52 % | -0,056 | -0,140 | -3,4 | -60,7 | -115,1 | -3033 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 279 | 8,0 | 52 % | -0,062 | -0,146 | -2,9 | -40,6 | -75,5 | -2032 | 0,00 |
| 22 | CCI 20 | retour | 349 | 10,0 | 51 % | -0,070 | -0,153 | -3,4 | -53,6 | -97,3 | -2678 | 0,00 |
| 10 | Aroon 25 | tendance | 131 | 3,7 | 31 % | -0,175 | -0,260 | -2,5 | -34,1 | -50,9 | -1705 | 0,00 |
| 28 | Pivots de la veille | retour | 37 | 1,1 | 43 % | -0,256 | -0,333 | -2,4 | -12,3 | -16,6 | -616 | 0,00 |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
