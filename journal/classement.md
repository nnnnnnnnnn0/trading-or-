# Classement cumulé des stratégies (paper trading 5 min)

Du 2026-11-09 au 2026-12-30 23:55 UTC (37 jours de bourse). **Aucune conclusion avant au moins 100 ordres par stratégie, t ≥ 2 et Deflated Sharpe ≥ 0,95.** Avec 28 stratégies, quelques-unes sembleront bonnes par chance : compare toujours au **témoin hasard** (n° 0).

R = risque d'un trade (2 × ATR). « R net » = après frais de base (0,02 %) ; « R stress » = frais de 0,05 %. Compte fictif de 10 000 $, risque 50 $ par ordre.

| N° | Stratégie | Famille | Ordres | Par jour de bourse | Gagnants | R brut moyen (sans frais) | R net moyen | t | R net cumulé | R stress cumulé | Gain net $ | Deflated Sharpe (28 essais) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 13 | Cassure de la veille | tendance | 41 | 1,1 | 46 % | 0,267 | 0,196 | 0,9 | 8,0 | 3,7 | 402 | 0,13 |
| 17 | Cassure avec volume | tendance | 55 | 1,5 | 45 % | 0,263 | 0,177 | 0,9 | 9,8 | 2,6 | 488 | 0,13 |
| 11 | Cassure ouverture Londres | tendance | 58 | 1,6 | 48 % | 0,250 | 0,158 | 0,9 | 9,2 | 1,2 | 459 | 0,12 |
| 6 | Ichimoku nuage | tendance | 141 | 3,8 | 45 % | 0,193 | 0,107 | 1,0 | 15,1 | -3,2 | 753 | 0,14 |
| 2 | Repli sur EMA 50 | tendance | 120 | 3,2 | 47 % | 0,186 | 0,097 | 0,8 | 11,7 | -4,3 | 583 | 0,10 |
| 15 | Compression Bollinger | tendance | 74 | 2,0 | 42 % | 0,186 | 0,079 | 0,5 | 5,8 | -6,0 | 292 | 0,06 |
| 4 | Supertrend 10x3 | tendance | 134 | 3,6 | 41 % | 0,158 | 0,072 | 0,6 | 9,7 | -7,7 | 483 | 0,08 |
| 1 | EMA 9/21 | tendance | 132 | 3,6 | 41 % | 0,126 | 0,041 | 0,4 | 5,4 | -11,4 | 270 | 0,04 |
| 5 | Donchian 48 | tendance | 153 | 4,1 | 43 % | 0,093 | 0,011 | 0,1 | 1,8 | -16,9 | 88 | 0,03 |
| 9 | Heikin-Ashi | tendance | 295 | 8,0 | 42 % | 0,093 | 0,009 | 0,1 | 2,6 | -34,7 | 128 | 0,03 |
| 16 | Momentum ROC 12 | tendance | 242 | 6,5 | 43 % | 0,088 | 0,004 | 0,0 | 0,9 | -29,7 | 43 | 0,02 |
| 7 | ADX/DI 14 | tendance | 46 | 1,2 | 46 % | 0,077 | -0,003 | -0,0 | -0,2 | -5,7 | -8 | 0,02 |
| 0 | Témoin hasard | tendance | 84 | 2,3 | 43 % | 0,081 | -0,006 | -0,0 | -0,5 | -11,5 | -26 | 0,02 |
| 3 | MACD 12-26-9 | tendance | 218 | 5,9 | 44 % | 0,069 | -0,011 | -0,1 | -2,4 | -28,8 | -122 | 0,01 |
| 8 | Parabolic SAR | tendance | 241 | 6,5 | 41 % | 0,049 | -0,034 | -0,4 | -8,2 | -38,1 | -410 | 0,01 |
| 19 | RSI 2 Connors | retour | 197 | 5,3 | 58 % | 0,044 | -0,042 | -0,7 | -8,3 | -33,9 | -417 | 0,00 |
| 27 | Avalement | retour | 53 | 1,4 | 57 % | 0,047 | -0,042 | -0,4 | -2,2 | -9,4 | -112 | 0,01 |
| 12 | Cassure ouverture New York | tendance | 55 | 1,5 | 38 % | -0,014 | -0,072 | -0,4 | -3,9 | -8,7 | -197 | 0,01 |
| 18 | RSI 14 | retour | 124 | 3,4 | 55 % | -0,007 | -0,080 | -1,1 | -9,9 | -23,5 | -495 | 0,00 |
| 26 | MFI 14 | retour | 71 | 1,9 | 55 % | -0,001 | -0,085 | -0,9 | -6,0 | -15,0 | -302 | 0,00 |
| 14 | Keltner 20x2 | tendance | 164 | 4,4 | 38 % | -0,010 | -0,096 | -1,0 | -15,8 | -36,9 | -789 | 0,00 |
| 25 | Z-score 50 | retour | 175 | 4,7 | 55 % | -0,016 | -0,100 | -1,6 | -17,5 | -39,8 | -877 | 0,00 |
| 24 | VWAP 2 écarts-types | retour | 140 | 3,8 | 55 % | -0,025 | -0,111 | -1,5 | -15,6 | -33,6 | -778 | 0,00 |
| 20 | Retour Bollinger | retour | 263 | 7,1 | 54 % | -0,046 | -0,130 | -2,5 | -34,3 | -67,7 | -1716 | 0,00 |
| 23 | Williams %R 14 | retour | 462 | 12,5 | 52 % | -0,066 | -0,151 | -3,8 | -70,0 | -128,9 | -3498 | 0,00 |
| 21 | Stochastique 14-3-3 | retour | 296 | 8,0 | 51 % | -0,071 | -0,156 | -3,2 | -46,3 | -83,9 | -2313 | 0,00 |
| 22 | CCI 20 | retour | 372 | 10,1 | 51 % | -0,073 | -0,158 | -3,6 | -58,6 | -105,8 | -2932 | 0,00 |
| 10 | Aroon 25 | tendance | 140 | 3,8 | 30 % | -0,202 | -0,289 | -2,9 | -40,5 | -58,8 | -2026 | 0,00 |
| 28 | Pivots de la veille | retour | 37 | 1,0 | 43 % | -0,256 | -0,333 | -2,4 | -12,3 | -16,6 | -616 | 0,00 |

Un bon backtest ne prouve rien sur l'avenir ; un mauvais est une information utile.
