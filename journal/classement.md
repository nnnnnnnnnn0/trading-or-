# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-14 23:55 UTC (25 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 36 | 1,4 | 50 % | 0,450 | 0,369 | 1,5 | 13,3 | 8,9 | 664 | 0,31 |
| 11 | Cassure ouverture Londres | tendance | 40 | 1,6 | 52 % | 0,400 | 0,316 | 1,5 | 12,6 | 7,6 | 632 | 0,29 |
| 12 | Cassure ouverture New York | tendance | 41 | 1,6 | 46 % | 0,201 | 0,146 | 0,7 | 6,0 | 2,6 | 299 | 0,09 |
| 4 | Supertrend 10x3 | tendance | 94 | 3,8 | 44 % | 0,216 | 0,135 | 1,0 | 12,7 | 1,4 | 636 | 0,14 |
| 0 | Témoin hasard | tendance | 59 | 2,4 | 47 % | 0,210 | 0,128 | 0,7 | 7,6 | 0,3 | 378 | 0,09 |
| 15 | Compression Bollinger | tendance | 56 | 2,2 | 45 % | 0,221 | 0,121 | 0,7 | 6,8 | -1,6 | 340 | 0,08 |
| 13 | Cassure de la veille | tendance | 31 | 1,2 | 42 % | 0,154 | 0,090 | 0,4 | 2,8 | -0,2 | 139 | 0,04 |
| 6 | Ichimoku nuage | tendance | 101 | 4,0 | 43 % | 0,144 | 0,063 | 0,5 | 6,4 | -5,8 | 320 | 0,06 |
| 5 | Donchian 48 | tendance | 112 | 4,5 | 45 % | 0,140 | 0,062 | 0,5 | 6,9 | -6,2 | 346 | 0,06 |
| 7 | ADX/DI 14 | tendance | 32 | 1,3 | 47 % | 0,131 | 0,056 | 0,2 | 1,8 | -1,8 | 89 | 0,03 |
| 1 | EMA 9/21 | tendance | 90 | 3,6 | 42 % | 0,129 | 0,048 | 0,3 | 4,3 | -6,5 | 217 | 0,04 |
| 9 | Heikin-Ashi | tendance | 214 | 8,6 | 43 % | 0,117 | 0,039 | 0,4 | 8,4 | -16,8 | 418 | 0,05 |
| 2 | Repli sur EMA 50 | tendance | 90 | 3,6 | 43 % | 0,123 | 0,039 | 0,3 | 3,5 | -7,8 | 176 | 0,04 |
| 16 | Momentum ROC 12 | tendance | 175 | 7,0 | 41 % | 0,062 | -0,018 | -0,2 | -3,2 | -24,2 | -160 | 0,01 |
| 27 | Avalement | retour | 39 | 1,6 | 56 % | 0,055 | -0,036 | -0,3 | -1,4 | -6,7 | -70 | 0,01 |
| 19 | RSI 2 Connors | retour | 139 | 5,6 | 58 % | 0,045 | -0,036 | -0,5 | -5,0 | -21,8 | -248 | 0,00 |
| 18 | RSI 14 | retour | 94 | 3,8 | 56 % | 0,022 | -0,048 | -0,5 | -4,5 | -14,3 | -223 | 0,00 |
| 8 | Parabolic SAR | tendance | 170 | 6,8 | 39 % | 0,013 | -0,064 | -0,7 | -10,9 | -30,6 | -543 | 0,00 |
| 24 | VWAP 2 écarts-types | retour | 104 | 4,2 | 57 % | -0,002 | -0,086 | -1,0 | -8,9 | -21,9 | -445 | 0,00 |
| 14 | Keltner 20x2 | tendance | 125 | 5,0 | 38 % | -0,005 | -0,086 | -0,7 | -10,8 | -26,0 | -538 | 0,00 |
| 25 | Z-score 50 | retour | 123 | 4,9 | 54 % | -0,008 | -0,088 | -1,2 | -10,9 | -25,6 | -543 | 0,00 |
| 3 | MACD 12-26-9 | tendance | 160 | 6,4 | 41 % | -0,020 | -0,096 | -1,0 | -15,3 | -33,5 | -767 | 0,00 |
| 20 | Retour Bollinger | retour | 184 | 7,4 | 55 % | -0,019 | -0,097 | -1,6 | -17,8 | -39,2 | -890 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 213 | 8,5 | 51 % | -0,077 | -0,156 | -2,7 | -33,3 | -58,6 | -1665 | 0,00 |
| 26 | MFI 14 | retour | 52 | 2,1 | 50 % | -0,082 | -0,158 | -1,3 | -8,2 | -14,2 | -412 | 0,00 |
| 23 | Williams %R 14 | retour | 333 | 13,3 | 51 % | -0,079 | -0,159 | -3,4 | -53,1 | -93,3 | -2656 | 0,00 |
| 22 | CCI 20 | retour | 273 | 10,9 | 49 % | -0,105 | -0,185 | -3,6 | -50,5 | -83,1 | -2524 | 0,00 |
| 10 | Aroon 25 | tendance | 97 | 3,9 | 31 % | -0,177 | -0,258 | -2,1 | -25,0 | -36,9 | -1252 | 0,00 |
| 28 | Pivots de la veille | retour | 22 | 0,9 | 36 % | -0,386 | -0,450 | -2,6 | -9,9 | -12,0 | -496 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
