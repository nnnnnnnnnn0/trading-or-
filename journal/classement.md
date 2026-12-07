# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-06 23:55 UTC (20 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 28 | 1,4 | 54 % | 0,528 | 0,445 | 1,7 | 12,5 | 9,0 | 623 | — |
| 2 | Repli sur EMA 50 | tendance | 63 | 3,1 | 48 % | 0,226 | 0,141 | 0,8 | 8,9 | 0,8 | 443 | 0,11 |
| 11 | Cassure ouverture Londres | tendance | 32 | 1,6 | 47 % | 0,224 | 0,140 | 0,6 | 4,5 | 0,5 | 224 | 0,07 |
| 15 | Compression Bollinger | tendance | 43 | 2,1 | 44 % | 0,201 | 0,099 | 0,5 | 4,3 | -2,3 | 214 | 0,06 |
| 0 | Témoin hasard | tendance | 46 | 2,3 | 46 % | 0,157 | 0,072 | 0,4 | 3,3 | -2,5 | 167 | 0,04 |
| 19 | RSI 2 Connors | retour | 102 | 5,1 | 64 % | 0,139 | 0,058 | 0,7 | 6,0 | -6,4 | 298 | 0,10 |
| 6 | Ichimoku nuage | tendance | 75 | 3,8 | 43 % | 0,123 | 0,041 | 0,3 | 3,0 | -6,2 | 152 | 0,04 |
| 13 | Cassure de la veille | tendance | 27 | 1,4 | 41 % | 0,103 | 0,039 | 0,2 | 1,1 | -1,5 | 53 | — |
| 4 | Supertrend 10x3 | tendance | 70 | 3,5 | 40 % | 0,121 | 0,037 | 0,2 | 2,6 | -6,1 | 131 | 0,03 |
| 12 | Cassure ouverture New York | tendance | 32 | 1,6 | 44 % | 0,091 | 0,036 | 0,2 | 1,1 | -1,5 | 57 | 0,03 |
| 5 | Donchian 48 | tendance | 85 | 4,2 | 44 % | 0,106 | 0,027 | 0,2 | 2,3 | -7,7 | 117 | 0,03 |
| 9 | Heikin-Ashi | tendance | 161 | 8,1 | 42 % | 0,061 | -0,019 | -0,2 | -3,0 | -22,2 | -149 | 0,01 |
| 14 | Keltner 20x2 | tendance | 95 | 4,8 | 41 % | 0,047 | -0,035 | -0,3 | -3,4 | -15,2 | -168 | 0,01 |
| 16 | Momentum ROC 12 | tendance | 132 | 6,6 | 41 % | 0,039 | -0,040 | -0,4 | -5,3 | -21,2 | -267 | 0,01 |
| 1 | EMA 9/21 | tendance | 71 | 3,5 | 39 % | 0,028 | -0,053 | -0,3 | -3,8 | -12,5 | -189 | 0,01 |
| 24 | VWAP 2 écarts-types | retour | 77 | 3,9 | 57 % | 0,011 | -0,076 | -0,8 | -5,8 | -15,8 | -292 | 0,00 |
| 25 | Z-score 50 | retour | 99 | 5,0 | 55 % | -0,006 | -0,088 | -1,0 | -8,7 | -20,7 | -434 | 0,00 |
| 10 | Aroon 25 | tendance | 74 | 3,7 | 36 % | -0,013 | -0,096 | -0,6 | -7,1 | -16,4 | -357 | 0,00 |
| 26 | MFI 14 | retour | 40 | 2,0 | 52 % | -0,025 | -0,104 | -0,8 | -4,1 | -8,9 | -207 | 0,00 |
| 20 | Retour Bollinger | retour | 142 | 7,1 | 55 % | -0,028 | -0,107 | -1,5 | -15,2 | -31,9 | -758 | 0,00 |
| 27 | Avalement | retour | 35 | 1,8 | 51 % | -0,025 | -0,115 | -0,8 | -4,0 | -8,8 | -202 | 0,00 |
| 7 | ADX/DI 14 | tendance | 26 | 1,3 | 42 % | -0,045 | -0,122 | -0,5 | -3,2 | -6,1 | -158 | — |
| 18 | RSI 14 | retour | 79 | 4,0 | 52 % | -0,053 | -0,124 | -1,3 | -9,8 | -18,2 | -491 | 0,00 |
| 3 | MACD 12-26-9 | tendance | 120 | 6,0 | 39 % | -0,060 | -0,137 | -1,3 | -16,4 | -30,3 | -820 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 164 | 8,2 | 51 % | -0,075 | -0,156 | -2,3 | -25,5 | -45,3 | -1276 | 0,00 |
| 23 | Williams %R 14 | retour | 258 | 12,9 | 51 % | -0,080 | -0,162 | -3,0 | -41,8 | -73,3 | -2088 | 0,00 |
| 22 | CCI 20 | retour | 206 | 10,3 | 50 % | -0,097 | -0,178 | -3,0 | -36,6 | -61,4 | -1831 | 0,00 |
| 8 | Parabolic SAR | tendance | 126 | 6,3 | 36 % | -0,122 | -0,200 | -1,9 | -25,2 | -40,1 | -1262 | 0,00 |
| 28 | Pivots de la veille | retour | 17 | 0,8 | 35 % | -0,390 | -0,454 | -2,3 | -7,7 | -9,4 | -386 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
