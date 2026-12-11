# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-10 23:55 UTC (23 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 35 | 1,5 | 51 % | 0,492 | 0,410 | 1,7 | 14,4 | 10,1 | 718 | 0,36 |
| 11 | Cassure ouverture Londres | tendance | 38 | 1,7 | 50 % | 0,316 | 0,231 | 1,1 | 8,8 | 4,0 | 440 | 0,16 |
| 15 | Compression Bollinger | tendance | 54 | 2,3 | 46 % | 0,266 | 0,167 | 0,9 | 9,0 | 0,9 | 450 | 0,12 |
| 4 | Supertrend 10x3 | tendance | 86 | 3,7 | 44 % | 0,224 | 0,143 | 1,0 | 12,3 | 1,9 | 615 | 0,14 |
| 0 | Témoin hasard | tendance | 53 | 2,3 | 47 % | 0,196 | 0,113 | 0,6 | 6,0 | -0,6 | 300 | 0,07 |
| 12 | Cassure ouverture New York | tendance | 38 | 1,7 | 45 % | 0,138 | 0,084 | 0,4 | 3,2 | 0,1 | 159 | 0,05 |
| 6 | Ichimoku nuage | tendance | 94 | 4,1 | 43 % | 0,124 | 0,043 | 0,3 | 4,0 | -7,4 | 201 | 0,04 |
| 13 | Cassure de la veille | tendance | 30 | 1,3 | 40 % | 0,093 | 0,029 | 0,1 | 0,9 | -2,0 | 43 | 0,03 |
| 7 | ADX/DI 14 | tendance | 28 | 1,2 | 46 % | 0,101 | 0,027 | 0,1 | 0,7 | -2,4 | 37 | — |
| 2 | Repli sur EMA 50 | tendance | 82 | 3,6 | 43 % | 0,106 | 0,022 | 0,1 | 1,8 | -8,6 | 88 | 0,03 |
| 9 | Heikin-Ashi | tendance | 198 | 8,6 | 42 % | 0,092 | 0,013 | 0,1 | 2,7 | -20,6 | 134 | 0,03 |
| 5 | Donchian 48 | tendance | 104 | 4,5 | 42 % | 0,080 | 0,001 | 0,0 | 0,1 | -12,1 | 6 | 0,02 |
| 1 | EMA 9/21 | tendance | 83 | 3,6 | 41 % | 0,068 | -0,012 | -0,1 | -1,0 | -11,0 | -50 | 0,02 |
| 19 | RSI 2 Connors | retour | 124 | 5,4 | 60 % | 0,069 | -0,012 | -0,2 | -1,5 | -16,6 | -76 | 0,01 |
| 16 | Momentum ROC 12 | tendance | 162 | 7,0 | 41 % | 0,060 | -0,019 | -0,2 | -3,2 | -22,6 | -158 | 0,01 |
| 27 | Avalement | retour | 39 | 1,7 | 56 % | 0,055 | -0,036 | -0,3 | -1,4 | -6,7 | -70 | 0,01 |
| 18 | RSI 14 | retour | 88 | 3,8 | 57 % | 0,029 | -0,041 | -0,5 | -3,6 | -12,9 | -181 | 0,01 |
| 24 | VWAP 2 écarts-types | retour | 98 | 4,3 | 58 % | 0,023 | -0,061 | -0,7 | -6,0 | -18,3 | -299 | 0,00 |
| 3 | MACD 12-26-9 | tendance | 146 | 6,3 | 41 % | -0,002 | -0,078 | -0,8 | -11,4 | -28,1 | -572 | 0,00 |
| 25 | Z-score 50 | retour | 116 | 5,0 | 55 % | -0,001 | -0,081 | -1,0 | -9,4 | -23,4 | -471 | 0,00 |
| 20 | Retour Bollinger | retour | 169 | 7,3 | 56 % | -0,007 | -0,085 | -1,3 | -14,3 | -34,0 | -717 | 0,00 |
| 14 | Keltner 20x2 | tendance | 115 | 5,0 | 38 % | -0,019 | -0,101 | -0,8 | -11,6 | -25,7 | -581 | 0,00 |
| 8 | Parabolic SAR | tendance | 158 | 6,9 | 38 % | -0,031 | -0,109 | -1,1 | -17,2 | -35,6 | -859 | 0,00 |
| 26 | MFI 14 | retour | 47 | 2,0 | 51 % | -0,059 | -0,137 | -1,1 | -6,4 | -12,0 | -322 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 196 | 8,5 | 52 % | -0,065 | -0,144 | -2,4 | -28,2 | -51,5 | -1409 | 0,00 |
| 23 | Williams %R 14 | retour | 311 | 13,5 | 51 % | -0,079 | -0,159 | -3,3 | -49,5 | -87,0 | -2474 | 0,00 |
| 22 | CCI 20 | retour | 251 | 10,9 | 49 % | -0,101 | -0,181 | -3,4 | -45,3 | -75,3 | -2267 | 0,00 |
| 10 | Aroon 25 | tendance | 90 | 3,9 | 31 % | -0,168 | -0,249 | -1,9 | -22,4 | -33,4 | -1122 | 0,00 |
| 28 | Pivots de la veille | retour | 22 | 1,0 | 36 % | -0,386 | -0,450 | -2,6 | -9,9 | -12,0 | -496 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
