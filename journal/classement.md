# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-11-29 23:55 UTC (15 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 19 | 1,3 | 47 % | 0,407 | 0,319 | 1,0 | 6,1 | 3,6 | 303 | — |
| 2 | Repli sur EMA 50 | tendance | 48 | 3,2 | 50 % | 0,323 | 0,236 | 1,2 | 11,3 | 5,0 | 566 | 0,19 |
| 12 | Cassure ouverture New York | tendance | 22 | 1,5 | 55 % | 0,283 | 0,224 | 0,8 | 4,9 | 3,0 | 246 | — |
| 13 | Cassure de la veille | tendance | 17 | 1,1 | 47 % | 0,264 | 0,199 | 0,6 | 3,4 | 1,7 | 169 | — |
| 11 | Cassure ouverture Londres | tendance | 25 | 1,7 | 48 % | 0,200 | 0,115 | 0,5 | 2,9 | -0,3 | 143 | — |
| 6 | Ichimoku nuage | tendance | 58 | 3,9 | 45 % | 0,184 | 0,099 | 0,6 | 5,8 | -1,6 | 288 | 0,07 |
| 15 | Compression Bollinger | tendance | 32 | 2,1 | 44 % | 0,179 | 0,071 | 0,3 | 2,3 | -2,9 | 114 | 0,04 |
| 0 | Témoin hasard | tendance | 35 | 2,3 | 46 % | 0,132 | 0,046 | 0,2 | 1,6 | -2,9 | 81 | 0,03 |
| 4 | Supertrend 10x3 | tendance | 50 | 3,3 | 40 % | 0,132 | 0,044 | 0,2 | 2,2 | -4,4 | 110 | 0,03 |
| 1 | EMA 9/21 | tendance | 55 | 3,7 | 44 % | 0,128 | 0,042 | 0,2 | 2,3 | -4,8 | 115 | 0,03 |
| 19 | RSI 2 Connors | retour | 73 | 4,9 | 62 % | 0,113 | 0,030 | 0,3 | 2,2 | -6,8 | 110 | 0,04 |
| 9 | Heikin-Ashi | tendance | 122 | 8,1 | 42 % | 0,071 | -0,009 | -0,1 | -1,1 | -15,8 | -56 | 0,02 |
| 16 | Momentum ROC 12 | tendance | 99 | 6,6 | 40 % | 0,046 | -0,036 | -0,3 | -3,6 | -15,7 | -178 | 0,01 |
| 5 | Donchian 48 | tendance | 64 | 4,3 | 41 % | 0,043 | -0,036 | -0,2 | -2,3 | -9,9 | -115 | 0,01 |
| 10 | Aroon 25 | tendance | 56 | 3,7 | 38 % | 0,044 | -0,041 | -0,2 | -2,3 | -9,5 | -116 | 0,01 |
| 24 | VWAP 2 écarts-types | retour | 60 | 4,0 | 60 % | 0,047 | -0,044 | -0,4 | -2,6 | -10,7 | -131 | 0,01 |
| 25 | Z-score 50 | retour | 78 | 5,2 | 55 % | 0,010 | -0,070 | -0,7 | -5,4 | -14,7 | -271 | 0,00 |
| 7 | ADX/DI 14 | tendance | 17 | 1,1 | 47 % | 0,005 | -0,075 | -0,3 | -1,3 | -3,3 | -64 | — |
| 20 | Retour Bollinger | retour | 103 | 6,9 | 54 % | -0,041 | -0,122 | -1,4 | -12,5 | -25,0 | -627 | 0,00 |
| 18 | RSI 14 | retour | 56 | 3,7 | 52 % | -0,052 | -0,126 | -1,1 | -7,0 | -13,2 | -352 | 0,00 |
| 27 | Avalement | retour | 28 | 1,9 | 50 % | -0,056 | -0,148 | -0,9 | -4,1 | -8,0 | -207 | — |
| 14 | Keltner 20x2 | tendance | 71 | 4,7 | 38 % | -0,073 | -0,157 | -1,1 | -11,2 | -20,2 | -558 | 0,00 |
| 23 | Williams %R 14 | retour | 199 | 13,3 | 51 % | -0,078 | -0,161 | -2,7 | -32,1 | -57,0 | -1606 | 0,00 |
| 22 | CCI 20 | retour | 158 | 10,5 | 50 % | -0,084 | -0,166 | -2,5 | -26,2 | -45,7 | -1311 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 113 | 7,5 | 50 % | -0,082 | -0,167 | -2,1 | -18,9 | -33,3 | -945 | 0,00 |
| 3 | MACD 12-26-9 | tendance | 89 | 5,9 | 38 % | -0,111 | -0,188 | -1,6 | -16,8 | -27,1 | -838 | 0,00 |
| 26 | MFI 14 | retour | 30 | 2,0 | 47 % | -0,109 | -0,190 | -1,3 | -5,7 | -9,4 | -285 | 0,00 |
| 8 | Parabolic SAR | tendance | 95 | 6,3 | 35 % | -0,166 | -0,246 | -2,1 | -23,4 | -34,8 | -1170 | 0,00 |
| 28 | Pivots de la veille | retour | 11 | 0,7 | 27 % | -0,475 | -0,533 | -2,2 | -5,9 | -6,8 | -293 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
