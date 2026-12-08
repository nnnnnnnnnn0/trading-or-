# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-07 23:55 UTC (20 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 30 | 1,5 | 53 % | 0,540 | 0,457 | 1,8 | 13,7 | 10,0 | 686 | 0,39 |
| 11 | Cassure ouverture Londres | tendance | 34 | 1,7 | 47 % | 0,240 | 0,156 | 0,7 | 5,3 | 1,1 | 266 | 0,08 |
| 15 | Compression Bollinger | tendance | 45 | 2,2 | 44 % | 0,214 | 0,113 | 0,6 | 5,1 | -1,7 | 255 | 0,07 |
| 2 | Repli sur EMA 50 | tendance | 68 | 3,4 | 46 % | 0,192 | 0,108 | 0,7 | 7,3 | -1,3 | 366 | 0,08 |
| 6 | Ichimoku nuage | tendance | 80 | 4,0 | 44 % | 0,168 | 0,086 | 0,6 | 6,8 | -3,0 | 342 | 0,07 |
| 0 | Témoin hasard | tendance | 46 | 2,3 | 46 % | 0,157 | 0,072 | 0,4 | 3,3 | -2,5 | 167 | 0,04 |
| 13 | Cassure de la veille | tendance | 29 | 1,4 | 41 % | 0,130 | 0,066 | 0,3 | 1,9 | -0,9 | 96 | — |
| 4 | Supertrend 10x3 | tendance | 74 | 3,7 | 39 % | 0,113 | 0,031 | 0,2 | 2,3 | -6,9 | 113 | 0,03 |
| 5 | Donchian 48 | tendance | 91 | 4,5 | 43 % | 0,104 | 0,025 | 0,2 | 2,3 | -8,5 | 114 | 0,03 |
| 19 | RSI 2 Connors | retour | 110 | 5,5 | 62 % | 0,104 | 0,024 | 0,3 | 2,6 | -10,7 | 130 | 0,04 |
| 12 | Cassure ouverture New York | tendance | 33 | 1,6 | 42 % | 0,057 | 0,003 | 0,0 | 0,1 | -2,6 | 5 | 0,02 |
| 9 | Heikin-Ashi | tendance | 170 | 8,5 | 42 % | 0,082 | 0,002 | 0,0 | 0,4 | -19,8 | 21 | 0,02 |
| 24 | VWAP 2 écarts-types | retour | 82 | 4,1 | 60 % | 0,056 | -0,030 | -0,3 | -2,5 | -13,0 | -123 | 0,01 |
| 16 | Momentum ROC 12 | tendance | 138 | 6,9 | 41 % | 0,044 | -0,036 | -0,3 | -5,0 | -21,4 | -248 | 0,01 |
| 14 | Keltner 20x2 | tendance | 101 | 5,0 | 41 % | 0,037 | -0,045 | -0,4 | -4,5 | -17,0 | -227 | 0,01 |
| 7 | ADX/DI 14 | tendance | 27 | 1,4 | 44 % | 0,030 | -0,045 | -0,2 | -1,2 | -4,3 | -61 | — |
| 1 | EMA 9/21 | tendance | 74 | 3,7 | 39 % | 0,027 | -0,054 | -0,4 | -4,0 | -13,0 | -199 | 0,01 |
| 25 | Z-score 50 | retour | 102 | 5,1 | 55 % | -0,001 | -0,082 | -1,0 | -8,4 | -20,8 | -420 | 0,00 |
| 27 | Avalement | retour | 36 | 1,8 | 53 % | -0,003 | -0,093 | -0,7 | -3,4 | -8,2 | -168 | 0,00 |
| 20 | Retour Bollinger | retour | 150 | 7,5 | 55 % | -0,022 | -0,100 | -1,4 | -15,0 | -32,6 | -749 | 0,00 |
| 18 | RSI 14 | retour | 80 | 4,0 | 52 % | -0,043 | -0,114 | -1,2 | -9,1 | -17,7 | -457 | 0,00 |
| 26 | MFI 14 | retour | 41 | 2,0 | 51 % | -0,049 | -0,128 | -1,0 | -5,2 | -10,1 | -262 | 0,00 |
| 3 | MACD 12-26-9 | tendance | 125 | 6,2 | 39 % | -0,063 | -0,139 | -1,3 | -17,4 | -31,8 | -871 | 0,00 |
| 10 | Aroon 25 | tendance | 78 | 3,9 | 35 % | -0,064 | -0,146 | -1,0 | -11,4 | -21,1 | -571 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 171 | 8,6 | 51 % | -0,078 | -0,158 | -2,4 | -27,0 | -47,6 | -1352 | 0,00 |
| 23 | Williams %R 14 | retour | 269 | 13,4 | 51 % | -0,092 | -0,173 | -3,3 | -46,6 | -79,3 | -2328 | 0,00 |
| 22 | CCI 20 | retour | 215 | 10,8 | 49 % | -0,107 | -0,187 | -3,2 | -40,1 | -65,9 | -2006 | 0,00 |
| 8 | Parabolic SAR | tendance | 133 | 6,7 | 35 % | -0,121 | -0,199 | -1,9 | -26,5 | -42,0 | -1326 | 0,00 |
| 28 | Pivots de la veille | retour | 18 | 0,9 | 33 % | -0,423 | -0,489 | -2,6 | -8,8 | -10,6 | -440 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
