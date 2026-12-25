# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-23 23:55 UTC (32 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 48 | 1,5 | 50 % | 0,385 | 0,302 | 1,5 | 14,5 | 8,5 | 725 | 0,28 |
| 11 | Cassure ouverture Londres | tendance | 51 | 1,6 | 49 % | 0,271 | 0,184 | 1,0 | 9,4 | 2,7 | 469 | 0,14 |
| 2 | Repli sur EMA 50 | tendance | 103 | 3,2 | 48 % | 0,253 | 0,166 | 1,2 | 17,1 | 3,8 | 857 | 0,21 |
| 15 | Compression Bollinger | tendance | 64 | 2,0 | 44 % | 0,217 | 0,115 | 0,7 | 7,4 | -2,5 | 368 | 0,08 |
| 6 | Ichimoku nuage | tendance | 124 | 3,9 | 44 % | 0,191 | 0,107 | 0,9 | 13,2 | -2,5 | 661 | 0,12 |
| 13 | Cassure de la veille | tendance | 37 | 1,2 | 43 % | 0,149 | 0,081 | 0,4 | 3,0 | -0,8 | 149 | 0,04 |
| 4 | Supertrend 10x3 | tendance | 120 | 3,8 | 40 % | 0,133 | 0,049 | 0,4 | 5,9 | -9,3 | 294 | 0,05 |
| 1 | EMA 9/21 | tendance | 112 | 3,5 | 41 % | 0,115 | 0,032 | 0,2 | 3,5 | -10,5 | 177 | 0,04 |
| 9 | Heikin-Ashi | tendance | 260 | 8,1 | 43 % | 0,108 | 0,026 | 0,3 | 6,8 | -25,0 | 342 | 0,04 |
| 5 | Donchian 48 | tendance | 141 | 4,4 | 43 % | 0,089 | 0,010 | 0,1 | 1,3 | -15,5 | 67 | 0,02 |
| 0 | Témoin hasard | tendance | 73 | 2,3 | 42 % | 0,082 | -0,003 | -0,0 | -0,2 | -9,5 | -9 | 0,02 |
| 12 | Cassure ouverture New York | tendance | 48 | 1,5 | 40 % | 0,045 | -0,011 | -0,1 | -0,5 | -4,5 | -25 | 0,02 |
| 19 | RSI 2 Connors | retour | 171 | 5,3 | 60 % | 0,064 | -0,019 | -0,3 | -3,2 | -24,4 | -159 | 0,01 |
| 16 | Momentum ROC 12 | tendance | 217 | 6,8 | 41 % | 0,045 | -0,037 | -0,4 | -8,1 | -34,9 | -406 | 0,01 |
| 3 | MACD 12-26-9 | tendance | 193 | 6,0 | 43 % | 0,041 | -0,038 | -0,4 | -7,2 | -29,9 | -362 | 0,01 |
| 27 | Avalement | retour | 44 | 1,4 | 57 % | 0,046 | -0,042 | -0,3 | -1,9 | -7,7 | -93 | 0,01 |
| 8 | Parabolic SAR | tendance | 214 | 6,7 | 41 % | 0,035 | -0,045 | -0,5 | -9,7 | -35,3 | -484 | 0,01 |
| 7 | ADX/DI 14 | tendance | 37 | 1,2 | 43 % | 0,031 | -0,046 | -0,2 | -1,7 | -5,9 | -85 | 0,01 |
| 14 | Keltner 20x2 | tendance | 150 | 4,7 | 39 % | 0,002 | -0,082 | -0,8 | -12,2 | -31,0 | -612 | 0,00 |
| 18 | RSI 14 | retour | 114 | 3,6 | 54 % | -0,012 | -0,083 | -1,1 | -9,4 | -21,6 | -472 | 0,00 |
| 24 | VWAP 2 écarts-types | retour | 127 | 4,0 | 56 % | -0,018 | -0,102 | -1,3 | -13,0 | -29,1 | -648 | 0,00 |
| 26 | MFI 14 | retour | 59 | 1,8 | 53 % | -0,035 | -0,113 | -1,0 | -6,6 | -13,5 | -332 | 0,00 |
| 25 | Z-score 50 | retour | 157 | 4,9 | 54 % | -0,036 | -0,119 | -1,8 | -18,7 | -38,2 | -935 | 0,00 |
| 20 | Retour Bollinger | retour | 230 | 7,2 | 54 % | -0,041 | -0,122 | -2,2 | -28,2 | -56,1 | -1409 | 0,00 |
| 23 | Williams %R 14 | retour | 408 | 12,8 | 52 % | -0,061 | -0,144 | -3,4 | -58,6 | -109,3 | -2928 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 262 | 8,2 | 51 % | -0,073 | -0,155 | -3,0 | -40,6 | -72,8 | -2031 | 0,00 |
| 22 | CCI 20 | retour | 331 | 10,3 | 50 % | -0,099 | -0,181 | -3,9 | -60,0 | -100,9 | -2998 | 0,00 |
| 10 | Aroon 25 | tendance | 122 | 3,8 | 32 % | -0,153 | -0,237 | -2,2 | -28,9 | -44,4 | -1447 | 0,00 |
| 28 | Pivots de la veille | retour | 28 | 0,9 | 36 % | -0,392 | -0,465 | -3,1 | -13,0 | -16,0 | -650 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
