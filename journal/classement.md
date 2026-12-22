# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-21 23:55 UTC (30 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 46 | 1,5 | 50 % | 0,380 | 0,299 | 1,4 | 13,7 | 8,1 | 687 | 0,27 |
| 11 | Cassure ouverture Londres | tendance | 50 | 1,7 | 48 % | 0,266 | 0,179 | 0,9 | 9,0 | 2,4 | 448 | 0,13 |
| 2 | Repli sur EMA 50 | tendance | 102 | 3,4 | 47 % | 0,236 | 0,150 | 1,1 | 15,3 | 2,2 | 764 | 0,17 |
| 13 | Cassure de la veille | tendance | 36 | 1,2 | 44 % | 0,181 | 0,114 | 0,5 | 4,1 | 0,5 | 204 | 0,06 |
| 6 | Ichimoku nuage | tendance | 120 | 4,0 | 43 % | 0,194 | 0,111 | 0,9 | 13,3 | -1,7 | 663 | 0,12 |
| 15 | Compression Bollinger | tendance | 62 | 2,1 | 44 % | 0,208 | 0,108 | 0,6 | 6,7 | -2,6 | 334 | 0,08 |
| 4 | Supertrend 10x3 | tendance | 118 | 3,9 | 40 % | 0,127 | 0,044 | 0,4 | 5,1 | -9,6 | 257 | 0,04 |
| 9 | Heikin-Ashi | tendance | 251 | 8,4 | 43 % | 0,118 | 0,038 | 0,5 | 9,5 | -20,8 | 474 | 0,06 |
| 5 | Donchian 48 | tendance | 135 | 4,5 | 44 % | 0,104 | 0,025 | 0,2 | 3,4 | -12,6 | 169 | 0,03 |
| 12 | Cassure ouverture New York | tendance | 47 | 1,6 | 40 % | 0,067 | 0,012 | 0,1 | 0,5 | -3,4 | 27 | 0,02 |
| 1 | EMA 9/21 | tendance | 109 | 3,6 | 40 % | 0,091 | 0,008 | 0,1 | 0,9 | -12,7 | 43 | 0,02 |
| 0 | Témoin hasard | tendance | 73 | 2,4 | 42 % | 0,082 | -0,003 | -0,0 | -0,2 | -9,5 | -9 | 0,02 |
| 19 | RSI 2 Connors | retour | 166 | 5,5 | 60 % | 0,068 | -0,014 | -0,2 | -2,4 | -22,9 | -120 | 0,01 |
| 16 | Momentum ROC 12 | tendance | 209 | 7,0 | 42 % | 0,064 | -0,018 | -0,2 | -3,7 | -29,3 | -186 | 0,01 |
| 7 | ADX/DI 14 | tendance | 37 | 1,2 | 43 % | 0,031 | -0,046 | -0,2 | -1,7 | -5,9 | -85 | 0,01 |
| 8 | Parabolic SAR | tendance | 206 | 6,9 | 40 % | 0,026 | -0,054 | -0,6 | -11,1 | -35,6 | -553 | 0,00 |
| 3 | MACD 12-26-9 | tendance | 187 | 6,2 | 42 % | 0,020 | -0,058 | -0,7 | -10,9 | -32,8 | -544 | 0,00 |
| 27 | Avalement | retour | 43 | 1,4 | 56 % | 0,030 | -0,059 | -0,5 | -2,5 | -8,3 | -127 | 0,01 |
| 18 | RSI 14 | retour | 110 | 3,7 | 55 % | -0,006 | -0,077 | -1,0 | -8,4 | -20,0 | -421 | 0,00 |
| 25 | Z-score 50 | retour | 150 | 5,0 | 55 % | -0,015 | -0,097 | -1,4 | -14,5 | -32,9 | -725 | 0,00 |
| 24 | VWAP 2 écarts-types | retour | 123 | 4,1 | 56 % | -0,014 | -0,099 | -1,3 | -12,1 | -27,7 | -606 | 0,00 |
| 26 | MFI 14 | retour | 57 | 1,9 | 53 % | -0,025 | -0,103 | -0,9 | -5,9 | -12,5 | -293 | 0,00 |
| 20 | Retour Bollinger | retour | 223 | 7,4 | 55 % | -0,033 | -0,113 | -2,0 | -25,3 | -52,1 | -1264 | 0,00 |
| 14 | Keltner 20x2 | tendance | 145 | 4,8 | 37 % | -0,035 | -0,117 | -1,1 | -17,0 | -34,9 | -850 | 0,00 |
| 23 | Williams %R 14 | retour | 399 | 13,3 | 52 % | -0,058 | -0,141 | -3,3 | -56,3 | -105,7 | -2813 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 251 | 8,4 | 51 % | -0,070 | -0,152 | -2,8 | -38,1 | -68,7 | -1903 | 0,00 |
| 22 | CCI 20 | retour | 324 | 10,8 | 50 % | -0,094 | -0,176 | -3,7 | -56,9 | -96,8 | -2847 | 0,00 |
| 10 | Aroon 25 | tendance | 118 | 3,9 | 31 % | -0,175 | -0,258 | -2,4 | -30,4 | -45,1 | -1522 | 0,00 |
| 28 | Pivots de la veille | retour | 27 | 0,9 | 33 % | -0,435 | -0,506 | -3,3 | -13,7 | -16,5 | -683 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
