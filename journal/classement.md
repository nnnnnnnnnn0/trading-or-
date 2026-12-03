# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-01 23:55 UTC (16 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 23 | 1,4 | 48 % | 0,380 | 0,294 | 1,0 | 6,8 | 3,8 | 339 | — |
| 13 | Cassure de la veille | tendance | 21 | 1,3 | 48 % | 0,275 | 0,211 | 0,7 | 4,4 | 2,4 | 222 | — |
| 2 | Repli sur EMA 50 | tendance | 54 | 3,4 | 50 % | 0,292 | 0,206 | 1,1 | 11,1 | 4,1 | 556 | 0,17 |
| 11 | Cassure ouverture Londres | tendance | 27 | 1,7 | 48 % | 0,228 | 0,142 | 0,6 | 3,8 | 0,3 | 192 | — |
| 0 | Témoin hasard | tendance | 40 | 2,5 | 48 % | 0,216 | 0,131 | 0,6 | 5,2 | 0,1 | 261 | 0,07 |
| 12 | Cassure ouverture New York | tendance | 27 | 1,7 | 48 % | 0,186 | 0,128 | 0,5 | 3,5 | 1,1 | 173 | — |
| 6 | Ichimoku nuage | tendance | 64 | 4,0 | 45 % | 0,189 | 0,105 | 0,6 | 6,7 | -1,3 | 336 | 0,07 |
| 4 | Supertrend 10x3 | tendance | 60 | 3,8 | 42 % | 0,158 | 0,072 | 0,4 | 4,3 | -3,4 | 216 | 0,05 |
| 15 | Compression Bollinger | tendance | 38 | 2,4 | 42 % | 0,151 | 0,047 | 0,2 | 1,8 | -4,1 | 89 | 0,03 |
| 19 | RSI 2 Connors | retour | 82 | 5,1 | 61 % | 0,087 | 0,005 | 0,1 | 0,4 | -9,7 | 20 | 0,02 |
| 1 | EMA 9/21 | tendance | 62 | 3,9 | 42 % | 0,071 | -0,014 | -0,1 | -0,9 | -8,7 | -43 | 0,02 |
| 24 | VWAP 2 écarts-types | retour | 70 | 4,4 | 61 % | 0,072 | -0,017 | -0,2 | -1,2 | -10,5 | -60 | 0,01 |
| 9 | Heikin-Ashi | tendance | 141 | 8,8 | 41 % | 0,061 | -0,019 | -0,2 | -2,7 | -19,6 | -133 | 0,01 |
| 10 | Aroon 25 | tendance | 64 | 4,0 | 39 % | 0,055 | -0,030 | -0,2 | -1,9 | -10,0 | -95 | 0,01 |
| 5 | Donchian 48 | tendance | 73 | 4,6 | 40 % | 0,024 | -0,055 | -0,4 | -4,0 | -12,7 | -201 | 0,01 |
| 25 | Z-score 50 | retour | 88 | 5,5 | 56 % | 0,015 | -0,065 | -0,7 | -5,7 | -16,2 | -286 | 0,00 |
| 16 | Momentum ROC 12 | tendance | 115 | 7,2 | 40 % | 0,013 | -0,068 | -0,6 | -7,8 | -21,8 | -392 | 0,00 |
| 20 | Retour Bollinger | retour | 117 | 7,3 | 56 % | -0,020 | -0,100 | -1,3 | -11,7 | -25,8 | -587 | 0,00 |
| 7 | ADX/DI 14 | tendance | 19 | 1,2 | 47 % | -0,032 | -0,110 | -0,4 | -2,1 | -4,3 | -104 | — |
| 18 | RSI 14 | retour | 63 | 3,9 | 52 % | -0,047 | -0,119 | -1,1 | -7,5 | -14,3 | -374 | 0,00 |
| 26 | MFI 14 | retour | 34 | 2,1 | 50 % | -0,059 | -0,140 | -1,0 | -4,7 | -8,8 | -237 | 0,00 |
| 27 | Avalement | retour | 30 | 1,9 | 50 % | -0,061 | -0,153 | -1,0 | -4,6 | -8,8 | -230 | 0,00 |
| 23 | Williams %R 14 | retour | 224 | 14,0 | 51 % | -0,071 | -0,154 | -2,7 | -34,5 | -62,2 | -1723 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 132 | 8,2 | 51 % | -0,080 | -0,164 | -2,2 | -21,6 | -38,2 | -1081 | 0,00 |
| 22 | CCI 20 | retour | 178 | 11,1 | 50 % | -0,082 | -0,164 | -2,6 | -29,2 | -51,0 | -1461 | 0,00 |
| 14 | Keltner 20x2 | tendance | 81 | 5,1 | 37 % | -0,089 | -0,172 | -1,3 | -14,0 | -24,1 | -698 | 0,00 |
| 3 | MACD 12-26-9 | tendance | 101 | 6,3 | 38 % | -0,115 | -0,192 | -1,7 | -19,4 | -31,0 | -969 | 0,00 |
| 8 | Parabolic SAR | tendance | 108 | 6,8 | 36 % | -0,131 | -0,210 | -1,9 | -22,7 | -35,5 | -1133 | 0,00 |
| 28 | Pivots de la veille | retour | 13 | 0,8 | 23 % | -0,556 | -0,617 | -2,9 | -8,0 | -9,2 | -401 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
