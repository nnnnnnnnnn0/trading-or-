# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-03 23:55 UTC (18 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 26 | 1,4 | 54 % | 0,530 | 0,446 | 1,6 | 11,6 | 8,3 | 579 | — |
| 11 | Cassure ouverture Londres | tendance | 30 | 1,7 | 50 % | 0,305 | 0,221 | 0,9 | 6,6 | 2,8 | 331 | 0,12 |
| 13 | Cassure de la veille | tendance | 24 | 1,3 | 46 % | 0,241 | 0,178 | 0,7 | 4,3 | 2,0 | 214 | — |
| 2 | Repli sur EMA 50 | tendance | 60 | 3,3 | 48 % | 0,238 | 0,153 | 0,9 | 9,2 | 1,5 | 459 | 0,12 |
| 0 | Témoin hasard | tendance | 44 | 2,4 | 48 % | 0,210 | 0,125 | 0,6 | 5,5 | -0,1 | 275 | 0,07 |
| 15 | Compression Bollinger | tendance | 41 | 2,3 | 44 % | 0,187 | 0,084 | 0,4 | 3,5 | -2,8 | 173 | 0,05 |
| 6 | Ichimoku nuage | tendance | 71 | 3,9 | 44 % | 0,144 | 0,062 | 0,4 | 4,4 | -4,4 | 219 | 0,05 |
| 4 | Supertrend 10x3 | tendance | 66 | 3,7 | 41 % | 0,143 | 0,060 | 0,4 | 3,9 | -4,3 | 197 | 0,05 |
| 19 | RSI 2 Connors | retour | 95 | 5,3 | 63 % | 0,137 | 0,057 | 0,7 | 5,4 | -6,0 | 269 | 0,09 |
| 5 | Donchian 48 | tendance | 79 | 4,4 | 43 % | 0,103 | 0,023 | 0,2 | 1,8 | -7,6 | 91 | 0,03 |
| 12 | Cassure ouverture New York | tendance | 31 | 1,7 | 42 % | 0,052 | -0,003 | -0,0 | -0,1 | -2,7 | -5 | 0,02 |
| 9 | Heikin-Ashi | tendance | 155 | 8,6 | 41 % | 0,057 | -0,023 | -0,2 | -3,6 | -22,3 | -180 | 0,01 |
| 16 | Momentum ROC 12 | tendance | 125 | 6,9 | 42 % | 0,050 | -0,031 | -0,3 | -3,8 | -18,9 | -191 | 0,01 |
| 14 | Keltner 20x2 | tendance | 89 | 4,9 | 40 % | 0,022 | -0,062 | -0,5 | -5,5 | -16,7 | -275 | 0,01 |
| 24 | VWAP 2 écarts-types | retour | 75 | 4,2 | 59 % | 0,024 | -0,064 | -0,6 | -4,8 | -14,6 | -239 | 0,00 |
| 25 | Z-score 50 | retour | 95 | 5,3 | 56 % | 0,014 | -0,068 | -0,8 | -6,5 | -18,1 | -323 | 0,00 |
| 1 | EMA 9/21 | tendance | 67 | 3,7 | 39 % | 0,000 | -0,082 | -0,5 | -5,5 | -13,7 | -274 | 0,01 |
| 10 | Aroon 25 | tendance | 70 | 3,9 | 37 % | 0,000 | -0,083 | -0,5 | -5,8 | -14,6 | -292 | 0,01 |
| 26 | MFI 14 | retour | 38 | 2,1 | 53 % | -0,020 | -0,098 | -0,7 | -3,7 | -8,1 | -185 | 0,00 |
| 20 | Retour Bollinger | retour | 134 | 7,4 | 56 % | -0,021 | -0,101 | -1,4 | -13,5 | -29,4 | -674 | 0,00 |
| 18 | RSI 14 | retour | 71 | 3,9 | 52 % | -0,055 | -0,127 | -1,2 | -9,0 | -16,7 | -451 | 0,00 |
| 7 | ADX/DI 14 | tendance | 23 | 1,3 | 43 % | -0,051 | -0,128 | -0,5 | -2,9 | -5,6 | -147 | — |
| 23 | Williams %R 14 | retour | 246 | 13,7 | 52 % | -0,071 | -0,153 | -2,8 | -37,6 | -67,9 | -1882 | 0,00 |
| 27 | Avalement | retour | 32 | 1,8 | 50 % | -0,065 | -0,158 | -1,1 | -5,1 | -9,5 | -253 | 0,00 |
| 22 | CCI 20 | retour | 196 | 10,9 | 51 % | -0,080 | -0,161 | -2,6 | -31,5 | -55,2 | -1574 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 152 | 8,4 | 51 % | -0,089 | -0,170 | -2,5 | -25,9 | -44,3 | -1294 | 0,00 |
| 3 | MACD 12-26-9 | tendance | 115 | 6,4 | 37 % | -0,105 | -0,183 | -1,7 | -21,0 | -34,3 | -1050 | 0,00 |
| 8 | Parabolic SAR | tendance | 120 | 6,7 | 36 % | -0,128 | -0,207 | -2,0 | -24,8 | -39,0 | -1240 | 0,00 |
| 28 | Pivots de la veille | retour | 14 | 0,8 | 29 % | -0,509 | -0,569 | -2,8 | -8,0 | -9,2 | -398 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
