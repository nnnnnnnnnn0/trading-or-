# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-11 23:55 UTC (24 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 17 | Cassure avec volume | tendance | 35 | 1,5 | 51 % | 0,492 | 0,410 | 1,7 | 14,4 | 10,1 | 718 | 0,36 |
| 11 | Cassure ouverture Londres | tendance | 39 | 1,6 | 51 % | 0,359 | 0,275 | 1,3 | 10,7 | 5,8 | 536 | 0,22 |
| 15 | Compression Bollinger | tendance | 55 | 2,3 | 45 % | 0,243 | 0,143 | 0,8 | 7,9 | -0,3 | 394 | 0,10 |
| 4 | Supertrend 10x3 | tendance | 90 | 3,8 | 43 % | 0,213 | 0,133 | 1,0 | 12,0 | 1,1 | 598 | 0,13 |
| 0 | Témoin hasard | tendance | 56 | 2,3 | 48 % | 0,209 | 0,127 | 0,7 | 7,1 | 0,2 | 355 | 0,09 |
| 12 | Cassure ouverture New York | tendance | 40 | 1,7 | 45 % | 0,156 | 0,101 | 0,5 | 4,1 | 0,7 | 203 | 0,06 |
| 7 | ADX/DI 14 | tendance | 31 | 1,3 | 48 % | 0,158 | 0,083 | 0,4 | 2,6 | -0,9 | 129 | 0,04 |
| 6 | Ichimoku nuage | tendance | 97 | 4,0 | 42 % | 0,129 | 0,048 | 0,4 | 4,7 | -7,0 | 235 | 0,04 |
| 5 | Donchian 48 | tendance | 108 | 4,5 | 44 % | 0,118 | 0,040 | 0,3 | 4,3 | -8,3 | 217 | 0,04 |
| 13 | Cassure de la veille | tendance | 30 | 1,2 | 40 % | 0,093 | 0,029 | 0,1 | 0,9 | -2,0 | 43 | 0,03 |
| 9 | Heikin-Ashi | tendance | 206 | 8,6 | 43 % | 0,102 | 0,023 | 0,3 | 4,8 | -19,3 | 242 | 0,04 |
| 1 | EMA 9/21 | tendance | 86 | 3,6 | 41 % | 0,076 | -0,004 | -0,0 | -0,3 | -10,7 | -17 | 0,02 |
| 2 | Repli sur EMA 50 | tendance | 87 | 3,6 | 41 % | 0,071 | -0,012 | -0,1 | -1,1 | -12,0 | -54 | 0,02 |
| 19 | RSI 2 Connors | retour | 135 | 5,6 | 59 % | 0,054 | -0,027 | -0,4 | -3,6 | -19,9 | -181 | 0,01 |
| 27 | Avalement | retour | 39 | 1,6 | 56 % | 0,055 | -0,036 | -0,3 | -1,4 | -6,7 | -70 | 0,01 |
| 16 | Momentum ROC 12 | tendance | 167 | 7,0 | 40 % | 0,043 | -0,037 | -0,4 | -6,2 | -26,2 | -311 | 0,01 |
| 18 | RSI 14 | retour | 90 | 3,8 | 57 % | 0,029 | -0,041 | -0,5 | -3,7 | -13,1 | -184 | 0,01 |
| 24 | VWAP 2 écarts-types | retour | 101 | 4,2 | 57 % | 0,010 | -0,073 | -0,9 | -7,4 | -20,1 | -371 | 0,00 |
| 3 | MACD 12-26-9 | tendance | 153 | 6,4 | 41 % | -0,003 | -0,079 | -0,8 | -12,0 | -29,4 | -601 | 0,00 |
| 25 | Z-score 50 | retour | 118 | 4,9 | 55 % | -0,003 | -0,083 | -1,1 | -9,8 | -24,0 | -491 | 0,00 |
| 20 | Retour Bollinger | retour | 175 | 7,3 | 56 % | -0,009 | -0,086 | -1,3 | -15,1 | -35,4 | -753 | 0,00 |
| 8 | Parabolic SAR | tendance | 165 | 6,9 | 38 % | -0,017 | -0,095 | -1,0 | -15,6 | -34,8 | -781 | 0,00 |
| 14 | Keltner 20x2 | tendance | 120 | 5,0 | 38 % | -0,031 | -0,112 | -1,0 | -13,5 | -28,1 | -674 | 0,00 |
| 26 | MFI 14 | retour | 50 | 2,1 | 52 % | -0,045 | -0,122 | -1,0 | -6,1 | -11,9 | -306 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 206 | 8,6 | 51 % | -0,065 | -0,144 | -2,4 | -29,7 | -54,1 | -1485 | 0,00 |
| 23 | Williams %R 14 | retour | 320 | 13,3 | 51 % | -0,071 | -0,151 | -3,2 | -48,4 | -86,9 | -2419 | 0,00 |
| 22 | CCI 20 | retour | 261 | 10,9 | 49 % | -0,104 | -0,184 | -3,5 | -48,0 | -79,1 | -2400 | 0,00 |
| 10 | Aroon 25 | tendance | 93 | 3,9 | 31 % | -0,162 | -0,244 | -1,9 | -22,7 | -34,0 | -1133 | 0,00 |
| 28 | Pivots de la veille | retour | 22 | 0,9 | 36 % | -0,386 | -0,450 | -2,6 | -9,9 | -12,0 | -496 | — |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
