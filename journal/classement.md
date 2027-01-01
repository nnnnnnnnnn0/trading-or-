# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-31 23:55 UTC (38 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 13 | Cassure de la veille | tendance | 47 | 1,2 | 47 % | 0,259 | 0,187 | 1,0 | 8,8 | 3,7 | 439 | 0,13 |
| 11 | Cassure ouverture Londres | tendance | 63 | 1,7 | 48 % | 0,233 | 0,141 | 0,8 | 8,9 | 0,1 | 444 | 0,11 |
| 17 | Cassure avec volume | tendance | 57 | 1,5 | 44 % | 0,219 | 0,133 | 0,7 | 7,6 | 0,2 | 380 | 0,09 |
| 6 | Ichimoku nuage | tendance | 148 | 3,9 | 44 % | 0,185 | 0,099 | 0,9 | 14,6 | -4,6 | 730 | 0,13 |
| 2 | Repli sur EMA 50 | tendance | 127 | 3,3 | 46 % | 0,157 | 0,068 | 0,6 | 8,6 | -8,4 | 430 | 0,07 |
| 4 | Supertrend 10x3 | tendance | 139 | 3,7 | 41 % | 0,149 | 0,062 | 0,5 | 8,6 | -9,5 | 430 | 0,06 |
| 15 | Compression Bollinger | tendance | 78 | 2,1 | 41 % | 0,164 | 0,057 | 0,4 | 4,4 | -8,1 | 221 | 0,05 |
| 1 | EMA 9/21 | tendance | 141 | 3,7 | 41 % | 0,123 | 0,038 | 0,3 | 5,4 | -12,7 | 268 | 0,04 |
| 5 | Donchian 48 | tendance | 158 | 4,2 | 44 % | 0,113 | 0,032 | 0,3 | 5,0 | -14,4 | 249 | 0,04 |
| 9 | Heikin-Ashi | tendance | 309 | 8,1 | 42 % | 0,090 | 0,005 | 0,1 | 1,7 | -37,7 | 84 | 0,02 |
| 3 | MACD 12-26-9 | tendance | 230 | 6,1 | 44 % | 0,084 | 0,003 | 0,0 | 0,7 | -27,4 | 34 | 0,02 |
| 7 | ADX/DI 14 | tendance | 49 | 1,3 | 45 % | 0,073 | -0,008 | -0,0 | -0,4 | -6,3 | -20 | 0,02 |
| 16 | Momentum ROC 12 | tendance | 259 | 6,8 | 41 % | 0,054 | -0,030 | -0,4 | -7,9 | -40,8 | -394 | 0,01 |
| 0 | Témoin hasard | tendance | 90 | 2,4 | 41 % | 0,049 | -0,038 | -0,3 | -3,4 | -15,1 | -169 | 0,01 |
| 8 | Parabolic SAR | tendance | 253 | 6,7 | 40 % | 0,043 | -0,041 | -0,5 | -10,3 | -42,0 | -516 | 0,01 |
| 19 | RSI 2 Connors | retour | 211 | 5,6 | 58 % | 0,045 | -0,042 | -0,7 | -9,0 | -36,6 | -448 | 0,00 |
| 12 | Cassure ouverture New York | tendance | 58 | 1,5 | 40 % | 0,008 | -0,050 | -0,3 | -2,9 | -8,0 | -145 | 0,01 |
| 26 | MFI 14 | retour | 76 | 2,0 | 57 % | 0,034 | -0,051 | -0,5 | -3,9 | -13,6 | -194 | 0,00 |
| 14 | Keltner 20x2 | tendance | 170 | 4,5 | 39 % | 0,014 | -0,072 | -0,7 | -12,3 | -34,3 | -616 | 0,00 |
| 27 | Avalement | retour | 55 | 1,4 | 55 % | 0,009 | -0,080 | -0,7 | -4,4 | -11,7 | -219 | 0,00 |
| 25 | Z-score 50 | retour | 182 | 4,8 | 55 % | -0,015 | -0,100 | -1,6 | -18,2 | -41,4 | -909 | 0,00 |
| 24 | VWAP 2 écarts-types | retour | 150 | 3,9 | 55 % | -0,020 | -0,106 | -1,5 | -16,0 | -35,4 | -799 | 0,00 |
| 20 | Retour Bollinger | retour | 277 | 7,3 | 55 % | -0,031 | -0,116 | -2,3 | -32,1 | -67,5 | -1607 | 0,00 |
| 18 | RSI 14 | retour | 133 | 3,5 | 53 % | -0,043 | -0,118 | -1,6 | -15,7 | -30,6 | -784 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 315 | 8,3 | 52 % | -0,054 | -0,140 | -2,9 | -44,1 | -84,6 | -2205 | 0,00 |
| 23 | Williams %R 14 | retour | 494 | 13,0 | 52 % | -0,055 | -0,141 | -3,7 | -69,7 | -133,3 | -3484 | 0,00 |
| 22 | CCI 20 | retour | 397 | 10,4 | 52 % | -0,064 | -0,150 | -3,5 | -59,5 | -110,4 | -2975 | 0,00 |
| 10 | Aroon 25 | tendance | 148 | 3,9 | 30 % | -0,209 | -0,297 | -3,1 | -43,9 | -63,4 | -2196 | 0,00 |
| 28 | Pivots de la veille | retour | 42 | 1,1 | 43 % | -0,262 | -0,341 | -2,6 | -14,3 | -19,3 | -715 | 0,00 |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
