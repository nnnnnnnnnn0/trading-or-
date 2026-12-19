# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-18 23:55 UTC (29 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 45 | 1,6 | 49 % | 0,387 | 0,305 | 1,4 | 13,7 | 8,2 | 685 | 0,27 |
| 11 | Cassure ouverture Londres | tendance | 49 | 1,7 | 47 % | 0,265 | 0,179 | 0,9 | 8,8 | 2,4 | 438 | 0,13 |
| 15 | Compression Bollinger | tendance | 60 | 2,1 | 45 % | 0,240 | 0,140 | 0,8 | 8,4 | -0,6 | 419 | 0,10 |
| 2 | Repli sur EMA 50 | tendance | 99 | 3,4 | 45 % | 0,194 | 0,108 | 0,8 | 10,7 | -1,9 | 537 | 0,10 |
| 13 | Cassure de la veille | tendance | 35 | 1,2 | 43 % | 0,174 | 0,108 | 0,5 | 3,8 | 0,3 | 189 | 0,05 |
| 6 | Ichimoku nuage | tendance | 117 | 4,0 | 42 % | 0,152 | 0,069 | 0,6 | 8,1 | -6,3 | 405 | 0,07 |
| 9 | Heikin-Ashi | tendance | 243 | 8,4 | 44 % | 0,134 | 0,055 | 0,7 | 13,4 | -15,4 | 671 | 0,08 |
| 1 | EMA 9/21 | tendance | 105 | 3,6 | 42 % | 0,132 | 0,050 | 0,4 | 5,3 | -7,6 | 265 | 0,05 |
| 4 | Supertrend 10x3 | tendance | 115 | 4,0 | 40 % | 0,130 | 0,048 | 0,4 | 5,5 | -8,8 | 273 | 0,05 |
| 12 | Cassure ouverture New York | tendance | 45 | 1,6 | 42 % | 0,095 | 0,039 | 0,2 | 1,8 | -2,0 | 89 | 0,03 |
| 5 | Donchian 48 | tendance | 132 | 4,6 | 43 % | 0,111 | 0,032 | 0,3 | 4,3 | -11,2 | 214 | 0,04 |
| 0 | Témoin hasard | tendance | 70 | 2,4 | 43 % | 0,104 | 0,021 | 0,1 | 1,5 | -7,3 | 73 | 0,03 |
| 16 | Momentum ROC 12 | tendance | 203 | 7,0 | 41 % | 0,064 | -0,017 | -0,2 | -3,5 | -28,1 | -174 | 0,01 |
| 7 | ADX/DI 14 | tendance | 36 | 1,2 | 44 % | 0,059 | -0,017 | -0,1 | -0,6 | -4,8 | -31 | 0,02 |
| 27 | Avalement | retour | 42 | 1,4 | 57 % | 0,054 | -0,035 | -0,3 | -1,5 | -7,1 | -74 | 0,01 |
| 8 | Parabolic SAR | tendance | 197 | 6,8 | 41 % | 0,042 | -0,037 | -0,4 | -7,2 | -30,4 | -361 | 0,01 |
| 19 | RSI 2 Connors | retour | 160 | 5,5 | 58 % | 0,044 | -0,037 | -0,6 | -5,9 | -25,3 | -295 | 0,00 |
| 3 | MACD 12-26-9 | tendance | 179 | 6,2 | 43 % | 0,038 | -0,039 | -0,4 | -7,0 | -27,5 | -348 | 0,01 |
| 18 | RSI 14 | retour | 109 | 3,8 | 55 % | 0,003 | -0,067 | -0,8 | -7,4 | -18,8 | -368 | 0,00 |
| 24 | VWAP 2 écarts-types | retour | 122 | 4,2 | 57 % | -0,006 | -0,090 | -1,2 | -11,0 | -26,4 | -551 | 0,00 |
| 20 | Retour Bollinger | retour | 214 | 7,4 | 55 % | -0,033 | -0,112 | -1,9 | -24,0 | -49,2 | -1198 | 0,00 |
| 14 | Keltner 20x2 | tendance | 143 | 4,9 | 37 % | -0,032 | -0,113 | -1,1 | -16,2 | -33,6 | -808 | 0,00 |
| 26 | MFI 14 | retour | 56 | 1,9 | 52 % | -0,039 | -0,116 | -1,0 | -6,5 | -12,9 | -324 | 0,00 |
| 25 | Z-score 50 | retour | 143 | 4,9 | 53 % | -0,040 | -0,121 | -1,7 | -17,3 | -34,6 | -864 | 0,00 |
| 23 | Williams %R 14 | retour | 385 | 13,3 | 52 % | -0,063 | -0,144 | -3,3 | -55,5 | -102,4 | -2776 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 243 | 8,4 | 51 % | -0,068 | -0,148 | -2,7 | -36,1 | -65,3 | -1804 | 0,00 |
| 22 | CCI 20 | retour | 310 | 10,7 | 49 % | -0,101 | -0,182 | -3,8 | -56,4 | -93,8 | -2820 | 0,00 |
| 10 | Aroon 25 | tendance | 115 | 4,0 | 30 % | -0,187 | -0,270 | -2,4 | -31,0 | -45,2 | -1551 | 0,00 |
| 28 | Pivots de la veille | retour | 27 | 0,9 | 33 % | -0,435 | -0,506 | -3,3 | -13,7 | -16,5 | -683 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
