# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-28 23:55 UTC (35 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 53 | 1,5 | 47 % | 0,311 | 0,227 | 1,2 | 12,0 | 5,3 | 600 | 0,18 |
| 13 | Cassure de la veille | tendance | 40 | 1,1 | 45 % | 0,224 | 0,154 | 0,7 | 6,2 | 2,0 | 309 | 0,09 |
| 11 | Cassure ouverture Londres | tendance | 56 | 1,6 | 48 % | 0,241 | 0,151 | 0,9 | 8,5 | 0,9 | 423 | 0,11 |
| 6 | Ichimoku nuage | tendance | 136 | 3,9 | 46 % | 0,220 | 0,134 | 1,2 | 18,2 | 0,7 | 912 | 0,19 |
| 2 | Repli sur EMA 50 | tendance | 115 | 3,3 | 46 % | 0,175 | 0,087 | 0,7 | 10,0 | -5,2 | 499 | 0,09 |
| 15 | Compression Bollinger | tendance | 73 | 2,1 | 41 % | 0,161 | 0,055 | 0,3 | 4,0 | -7,6 | 201 | 0,04 |
| 4 | Supertrend 10x3 | tendance | 129 | 3,7 | 40 % | 0,124 | 0,038 | 0,3 | 5,0 | -11,6 | 248 | 0,04 |
| 1 | EMA 9/21 | tendance | 128 | 3,7 | 41 % | 0,114 | 0,030 | 0,3 | 3,8 | -12,3 | 191 | 0,04 |
| 5 | Donchian 48 | tendance | 148 | 4,2 | 43 % | 0,089 | 0,009 | 0,1 | 1,3 | -16,6 | 65 | 0,02 |
| 9 | Heikin-Ashi | tendance | 284 | 8,1 | 42 % | 0,086 | 0,002 | 0,0 | 0,7 | -34,9 | 34 | 0,02 |
| 27 | Avalement | retour | 51 | 1,5 | 59 % | 0,088 | -0,001 | -0,0 | -0,0 | -6,8 | -2 | 0,02 |
| 0 | Témoin hasard | tendance | 80 | 2,3 | 42 % | 0,060 | -0,026 | -0,2 | -2,1 | -12,3 | -103 | 0,01 |
| 19 | RSI 2 Connors | retour | 190 | 5,4 | 59 % | 0,055 | -0,030 | -0,5 | -5,7 | -29,9 | -286 | 0,01 |
| 16 | Momentum ROC 12 | tendance | 236 | 6,7 | 42 % | 0,052 | -0,032 | -0,4 | -7,5 | -37,1 | -375 | 0,01 |
| 12 | Cassure ouverture New York | tendance | 53 | 1,5 | 40 % | 0,023 | -0,034 | -0,2 | -1,8 | -6,3 | -89 | 0,01 |
| 3 | MACD 12-26-9 | tendance | 210 | 6,0 | 43 % | 0,046 | -0,034 | -0,4 | -7,1 | -32,2 | -357 | 0,01 |
| 18 | RSI 14 | retour | 117 | 3,3 | 56 % | 0,008 | -0,064 | -0,8 | -7,5 | -20,1 | -375 | 0,00 |
| 8 | Parabolic SAR | tendance | 232 | 6,6 | 40 % | 0,016 | -0,066 | -0,8 | -15,2 | -43,6 | -762 | 0,00 |
| 26 | MFI 14 | retour | 65 | 1,9 | 55 % | 0,011 | -0,072 | -0,7 | -4,7 | -12,7 | -233 | 0,00 |
| 7 | ADX/DI 14 | tendance | 42 | 1,2 | 43 % | 0,008 | -0,072 | -0,4 | -3,0 | -8,0 | -151 | 0,01 |
| 24 | VWAP 2 écarts-types | retour | 135 | 3,9 | 56 % | -0,015 | -0,100 | -1,4 | -13,5 | -30,6 | -673 | 0,00 |
| 25 | Z-score 50 | retour | 170 | 4,9 | 55 % | -0,017 | -0,101 | -1,6 | -17,2 | -38,6 | -861 | 0,00 |
| 20 | Retour Bollinger | retour | 252 | 7,2 | 56 % | -0,018 | -0,101 | -1,9 | -25,5 | -57,0 | -1277 | 0,00 |
| 14 | Keltner 20x2 | tendance | 157 | 4,5 | 38 % | -0,024 | -0,108 | -1,1 | -17,0 | -36,9 | -849 | 0,00 |
| 23 | Williams %R 14 | retour | 447 | 12,8 | 52 % | -0,055 | -0,139 | -3,5 | -62,2 | -118,8 | -3108 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 282 | 8,1 | 52 % | -0,056 | -0,140 | -2,8 | -39,4 | -74,7 | -1971 | 0,00 |
| 22 | CCI 20 | retour | 361 | 10,3 | 51 % | -0,069 | -0,153 | -3,4 | -55,3 | -100,7 | -2763 | 0,00 |
| 10 | Aroon 25 | tendance | 136 | 3,9 | 31 % | -0,179 | -0,265 | -2,6 | -36,1 | -53,7 | -1804 | 0,00 |
| 28 | Pivots de la veille | retour | 37 | 1,1 | 43 % | -0,256 | -0,333 | -2,4 | -12,3 | -16,6 | -616 | 0,00 |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
