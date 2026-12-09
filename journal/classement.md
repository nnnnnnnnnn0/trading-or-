# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-08 23:55 UTC (21 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 32 | 1,5 | 53 % | 0,538 | 0,455 | 1,8 | 14,5 | 10,5 | 727 | 0,41 |
| 11 | Cassure ouverture Londres | tendance | 36 | 1,7 | 50 % | 0,286 | 0,201 | 0,9 | 7,2 | 2,7 | 362 | 0,12 |
| 15 | Compression Bollinger | tendance | 48 | 2,3 | 46 % | 0,242 | 0,140 | 0,7 | 6,7 | -0,6 | 336 | 0,09 |
| 2 | Repli sur EMA 50 | tendance | 73 | 3,5 | 45 % | 0,166 | 0,082 | 0,5 | 6,0 | -3,2 | 300 | 0,06 |
| 13 | Cassure de la veille | tendance | 29 | 1,4 | 41 % | 0,130 | 0,066 | 0,3 | 1,9 | -0,9 | 96 | — |
| 0 | Témoin hasard | tendance | 48 | 2,3 | 46 % | 0,133 | 0,050 | 0,3 | 2,4 | -3,7 | 119 | 0,04 |
| 4 | Supertrend 10x3 | tendance | 77 | 3,7 | 40 % | 0,123 | 0,041 | 0,3 | 3,2 | -6,3 | 159 | 0,04 |
| 5 | Donchian 48 | tendance | 94 | 4,5 | 44 % | 0,113 | 0,034 | 0,3 | 3,2 | -8,1 | 158 | 0,04 |
| 12 | Cassure ouverture New York | tendance | 35 | 1,7 | 43 % | 0,088 | 0,033 | 0,2 | 1,2 | -1,7 | 58 | 0,03 |
| 6 | Ichimoku nuage | tendance | 86 | 4,1 | 42 % | 0,106 | 0,024 | 0,2 | 2,0 | -8,5 | 102 | 0,03 |
| 19 | RSI 2 Connors | retour | 116 | 5,5 | 61 % | 0,092 | 0,011 | 0,1 | 1,2 | -12,9 | 62 | 0,03 |
| 16 | Momentum ROC 12 | tendance | 146 | 7,0 | 41 % | 0,057 | -0,023 | -0,2 | -3,3 | -20,9 | -166 | 0,01 |
| 9 | Heikin-Ashi | tendance | 180 | 8,6 | 42 % | 0,056 | -0,023 | -0,2 | -4,1 | -25,5 | -207 | 0,01 |
| 24 | VWAP 2 écarts-types | retour | 85 | 4,0 | 60 % | 0,060 | -0,026 | -0,3 | -2,2 | -13,2 | -112 | 0,01 |
| 14 | Keltner 20x2 | tendance | 103 | 4,9 | 41 % | 0,046 | -0,036 | -0,3 | -3,7 | -16,4 | -185 | 0,01 |
| 7 | ADX/DI 14 | tendance | 27 | 1,3 | 44 % | 0,030 | -0,045 | -0,2 | -1,2 | -4,3 | -61 | — |
| 1 | EMA 9/21 | tendance | 78 | 3,7 | 40 % | 0,028 | -0,053 | -0,4 | -4,1 | -13,6 | -207 | 0,01 |
| 27 | Avalement | retour | 38 | 1,8 | 55 % | 0,037 | -0,054 | -0,4 | -2,0 | -7,2 | -102 | 0,01 |
| 25 | Z-score 50 | retour | 105 | 5,0 | 56 % | 0,020 | -0,062 | -0,8 | -6,5 | -19,3 | -323 | 0,00 |
| 18 | RSI 14 | retour | 83 | 4,0 | 54 % | -0,015 | -0,086 | -0,9 | -7,1 | -16,0 | -356 | 0,00 |
| 20 | Retour Bollinger | retour | 155 | 7,4 | 56 % | -0,008 | -0,087 | -1,3 | -13,4 | -31,7 | -670 | 0,00 |
| 3 | MACD 12-26-9 | tendance | 131 | 6,2 | 40 % | -0,052 | -0,130 | -1,3 | -17,0 | -32,2 | -850 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 180 | 8,6 | 52 % | -0,064 | -0,145 | -2,3 | -26,0 | -47,8 | -1302 | 0,00 |
| 26 | MFI 14 | retour | 44 | 2,1 | 50 % | -0,074 | -0,152 | -1,2 | -6,7 | -11,9 | -335 | 0,00 |
| 23 | Williams %R 14 | retour | 280 | 13,3 | 51 % | -0,086 | -0,167 | -3,3 | -46,9 | -81,1 | -2343 | 0,00 |
| 22 | CCI 20 | retour | 228 | 10,9 | 50 % | -0,089 | -0,169 | -3,0 | -38,6 | -66,1 | -1928 | 0,00 |
| 10 | Aroon 25 | tendance | 82 | 3,9 | 34 % | -0,091 | -0,173 | -1,3 | -14,2 | -24,4 | -711 | 0,00 |
| 8 | Parabolic SAR | tendance | 142 | 6,8 | 35 % | -0,115 | -0,193 | -1,9 | -27,5 | -44,2 | -1373 | 0,00 |
| 28 | Pivots de la veille | retour | 18 | 0,9 | 33 % | -0,423 | -0,489 | -2,6 | -8,8 | -10,6 | -440 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
