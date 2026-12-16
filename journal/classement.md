# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-15 23:55 UTC (26 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 39 | 1,5 | 49 % | 0,416 | 0,333 | 1,4 | 13,0 | 8,2 | 650 | 0,27 |
| 11 | Cassure ouverture Londres | tendance | 41 | 1,6 | 51 % | 0,366 | 0,282 | 1,3 | 11,5 | 6,4 | 577 | 0,24 |
| 12 | Cassure ouverture New York | tendance | 41 | 1,6 | 46 % | 0,201 | 0,146 | 0,7 | 6,0 | 2,6 | 299 | 0,09 |
| 15 | Compression Bollinger | tendance | 56 | 2,2 | 45 % | 0,221 | 0,121 | 0,7 | 6,8 | -1,6 | 340 | 0,08 |
| 0 | Témoin hasard | tendance | 62 | 2,4 | 47 % | 0,198 | 0,115 | 0,7 | 7,1 | -0,6 | 357 | 0,08 |
| 4 | Supertrend 10x3 | tendance | 101 | 3,9 | 43 % | 0,182 | 0,100 | 0,8 | 10,1 | -2,3 | 505 | 0,10 |
| 13 | Cassure de la veille | tendance | 31 | 1,2 | 42 % | 0,154 | 0,090 | 0,4 | 2,8 | -0,2 | 139 | 0,04 |
| 7 | ADX/DI 14 | tendance | 33 | 1,3 | 48 % | 0,156 | 0,081 | 0,4 | 2,7 | -1,0 | 134 | 0,04 |
| 1 | EMA 9/21 | tendance | 94 | 3,6 | 44 % | 0,160 | 0,079 | 0,6 | 7,5 | -3,9 | 373 | 0,07 |
| 9 | Heikin-Ashi | tendance | 220 | 8,5 | 45 % | 0,144 | 0,065 | 0,7 | 14,3 | -11,7 | 715 | 0,09 |
| 2 | Repli sur EMA 50 | tendance | 93 | 3,6 | 44 % | 0,142 | 0,057 | 0,4 | 5,3 | -6,4 | 266 | 0,05 |
| 5 | Donchian 48 | tendance | 116 | 4,5 | 44 % | 0,126 | 0,048 | 0,4 | 5,6 | -8,1 | 278 | 0,05 |
| 6 | Ichimoku nuage | tendance | 105 | 4,0 | 42 % | 0,129 | 0,047 | 0,4 | 4,9 | -7,9 | 247 | 0,04 |
| 16 | Momentum ROC 12 | tendance | 181 | 7,0 | 41 % | 0,066 | -0,015 | -0,2 | -2,6 | -24,4 | -132 | 0,01 |
| 8 | Parabolic SAR | tendance | 175 | 6,7 | 41 % | 0,055 | -0,023 | -0,2 | -4,1 | -24,4 | -203 | 0,01 |
| 18 | RSI 14 | retour | 97 | 3,7 | 58 % | 0,045 | -0,025 | -0,3 | -2,4 | -12,6 | -122 | 0,01 |
| 19 | RSI 2 Connors | retour | 145 | 5,6 | 58 % | 0,044 | -0,037 | -0,5 | -5,4 | -23,0 | -270 | 0,00 |
| 27 | Avalement | retour | 40 | 1,5 | 55 % | 0,028 | -0,062 | -0,5 | -2,5 | -7,9 | -124 | 0,01 |
| 3 | MACD 12-26-9 | tendance | 165 | 6,3 | 42 % | 0,012 | -0,064 | -0,7 | -10,6 | -29,4 | -531 | 0,00 |
| 20 | Retour Bollinger | retour | 191 | 7,3 | 57 % | -0,000 | -0,078 | -1,3 | -14,9 | -37,3 | -747 | 0,00 |
| 25 | Z-score 50 | retour | 128 | 4,9 | 55 % | -0,006 | -0,087 | -1,2 | -11,1 | -26,6 | -555 | 0,00 |
| 24 | VWAP 2 écarts-types | retour | 110 | 4,2 | 55 % | -0,025 | -0,109 | -1,3 | -12,0 | -25,9 | -601 | 0,00 |
| 26 | MFI 14 | retour | 55 | 2,1 | 53 % | -0,037 | -0,113 | -1,0 | -6,2 | -12,6 | -312 | 0,00 |
| 14 | Keltner 20x2 | tendance | 129 | 5,0 | 37 % | -0,035 | -0,116 | -1,0 | -15,0 | -30,8 | -751 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 221 | 8,5 | 52 % | -0,055 | -0,135 | -2,4 | -29,8 | -56,3 | -1492 | 0,00 |
| 23 | Williams %R 14 | retour | 345 | 13,3 | 52 % | -0,061 | -0,141 | -3,1 | -48,8 | -90,6 | -2440 | 0,00 |
| 22 | CCI 20 | retour | 283 | 10,9 | 50 % | -0,093 | -0,173 | -3,4 | -48,9 | -82,9 | -2447 | 0,00 |
| 10 | Aroon 25 | tendance | 101 | 3,9 | 31 % | -0,172 | -0,253 | -2,1 | -25,5 | -37,8 | -1276 | 0,00 |
| 28 | Pivots de la veille | retour | 22 | 0,8 | 36 % | -0,386 | -0,450 | -2,6 | -9,9 | -12,0 | -496 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
