# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-11-30 23:55 UTC (15 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 22 | 1,5 | 45 % | 0,352 | 0,264 | 0,8 | 5,8 | 2,9 | 291 | — |
| 2 | Repli sur EMA 50 | tendance | 52 | 3,5 | 52 % | 0,342 | 0,255 | 1,4 | 13,3 | 6,5 | 664 | 0,24 |
| 13 | Cassure de la veille | tendance | 20 | 1,3 | 50 % | 0,292 | 0,227 | 0,7 | 4,5 | 2,6 | 227 | — |
| 12 | Cassure ouverture New York | tendance | 25 | 1,7 | 48 % | 0,160 | 0,103 | 0,4 | 2,6 | 0,4 | 128 | — |
| 6 | Ichimoku nuage | tendance | 63 | 4,2 | 44 % | 0,160 | 0,076 | 0,4 | 4,8 | -3,2 | 239 | 0,05 |
| 11 | Cassure ouverture Londres | tendance | 26 | 1,7 | 46 % | 0,160 | 0,074 | 0,3 | 1,9 | -1,4 | 96 | — |
| 0 | Témoin hasard | tendance | 37 | 2,5 | 46 % | 0,152 | 0,066 | 0,3 | 2,5 | -2,3 | 123 | 0,04 |
| 4 | Supertrend 10x3 | tendance | 55 | 3,7 | 42 % | 0,139 | 0,051 | 0,3 | 2,8 | -4,4 | 141 | 0,04 |
| 19 | RSI 2 Connors | retour | 76 | 5,1 | 61 % | 0,088 | 0,005 | 0,1 | 0,4 | -9,0 | 21 | 0,02 |
| 9 | Heikin-Ashi | tendance | 131 | 8,7 | 42 % | 0,077 | -0,003 | -0,0 | -0,4 | -16,1 | -20 | 0,02 |
| 10 | Aroon 25 | tendance | 61 | 4,1 | 39 % | 0,058 | -0,027 | -0,2 | -1,7 | -9,4 | -83 | 0,01 |
| 15 | Compression Bollinger | tendance | 35 | 2,3 | 40 % | 0,078 | -0,028 | -0,1 | -1,0 | -6,5 | -49 | 0,02 |
| 24 | VWAP 2 écarts-types | retour | 68 | 4,5 | 60 % | 0,052 | -0,037 | -0,4 | -2,5 | -11,7 | -127 | 0,01 |
| 5 | Donchian 48 | tendance | 67 | 4,5 | 40 % | 0,041 | -0,038 | -0,2 | -2,5 | -10,5 | -126 | 0,01 |
| 1 | EMA 9/21 | tendance | 60 | 4,0 | 40 % | 0,034 | -0,051 | -0,3 | -3,1 | -10,7 | -153 | 0,01 |
| 16 | Momentum ROC 12 | tendance | 105 | 7,0 | 41 % | 0,030 | -0,052 | -0,4 | -5,4 | -18,3 | -272 | 0,01 |
| 7 | ADX/DI 14 | tendance | 18 | 1,2 | 50 % | 0,021 | -0,057 | -0,2 | -1,0 | -3,2 | -52 | — |
| 25 | Z-score 50 | retour | 81 | 5,4 | 56 % | 0,016 | -0,064 | -0,7 | -5,2 | -14,9 | -260 | 0,00 |
| 20 | Retour Bollinger | retour | 111 | 7,4 | 56 % | -0,015 | -0,095 | -1,2 | -10,6 | -24,0 | -528 | 0,00 |
| 18 | RSI 14 | retour | 58 | 3,9 | 52 % | -0,055 | -0,128 | -1,1 | -7,4 | -13,8 | -371 | 0,00 |
| 27 | Avalement | retour | 28 | 1,9 | 50 % | -0,056 | -0,148 | -0,9 | -4,1 | -8,0 | -207 | — |
| 23 | Williams %R 14 | retour | 210 | 14,0 | 51 % | -0,076 | -0,159 | -2,7 | -33,4 | -59,6 | -1671 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 120 | 8,0 | 51 % | -0,075 | -0,160 | -2,1 | -19,2 | -34,5 | -962 | 0,00 |
| 26 | MFI 14 | retour | 33 | 2,2 | 48 % | -0,084 | -0,165 | -1,1 | -5,4 | -9,5 | -272 | 0,00 |
| 22 | CCI 20 | retour | 167 | 11,1 | 50 % | -0,088 | -0,170 | -2,6 | -28,4 | -48,9 | -1418 | 0,00 |
| 14 | Keltner 20x2 | tendance | 76 | 5,1 | 37 % | -0,094 | -0,179 | -1,3 | -13,6 | -23,2 | -679 | 0,00 |
| 3 | MACD 12-26-9 | tendance | 94 | 6,3 | 38 % | -0,102 | -0,179 | -1,5 | -16,9 | -27,8 | -843 | 0,00 |
| 8 | Parabolic SAR | tendance | 101 | 6,7 | 36 % | -0,137 | -0,217 | -1,9 | -21,9 | -33,9 | -1095 | 0,00 |
| 28 | Pivots de la veille | retour | 13 | 0,9 | 23 % | -0,556 | -0,617 | -2,9 | -8,0 | -9,2 | -401 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
