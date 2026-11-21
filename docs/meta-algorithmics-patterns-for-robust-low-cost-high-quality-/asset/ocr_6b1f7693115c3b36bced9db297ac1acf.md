Table 8.8 Remaining classification errors after the first M classes have been considered for the Weighted Confusion Matrix pattern and each of the three individual document classification engines. The last column provides the percent improvement for the meta-algorithm pattern over the best single engine (which is Mohomine for M = 1–5 and TF*IDF for M = 6–8). The meta-algorithm pattern is always significantly better than any single engine, and its relative improvement increases with M

| M | Weighted Confusion Matrix Pattern (%) | Bayesian (%) | Mohomine (%) | TF*IDF (%) | Improvement, Meta-algorithm (%)
|---|---|---|---|---|---|
| 1 | 20.13 | 37.59 | 22.69 | 28.69 | 11.3 |
| 2 | 9.61 | 27.12 | 12.00 | 16.16 | 19.9 |
| 3 | 6.13 | 21.70 | 8.21 | 10.98 | 25.3 |
| 4 | 4.28 | 18.07 | 6.60 | 7.63 | 35.2 |
| 5 | 3.08 | 15.70 | 5.44 | 5.70 | 43.4 |
| 6 | 2.28 | 13.61 | 4.58 | 4.56 | 50.0 |
| 7 | 1.73 | 11.73 | 4.19 | 3.59 | 51.8 |
| 8 | 1.19 | 9.85 | 3.81 | 2.63 | 54.8 |

Table 8.9 Remaining classification errors after the first M classes have been considered for the Weighted Confusion Matrix with Output Space Transformation pattern and each of the three individual document classification engines. The last column provides the percent improvement for the meta-algorithm pattern over the best single engine (which is Mohomine for M = 1–5 and TF*IDF for M = 6–8). This meta-algorithmic pattern is always significantly better than any single engine, but lesser so than the Weighted Confusion Matrix pattern of Table 8.8. The relative improvement of the meta-algorithmic pattern compared to the best single engine is maximum for M = 6 (46.9%), also unlike for the Weighted Confusion Matrix pattern (which continues to rise with M, reaching 54.8% by M = 8 in Table 8.8)

| M | Weighted Confusion Matrix with Output Space Transformation pattern (%) | Bayesian (%) | Mohomine (%) | TF*IDF (%) | Improvement, Meta-algorithm (%)
|---|---|---|---|---|---|
| 1 | 19.74 | 37.59 | 22.69 | 28.69 | 13.0 |
| 2 | 9.36 | 27.12 | 12.00 | 16.16 | 21.9 |
| 3 | 5.78 | 21.70 | 8.21 | 10.98 | 29.6 |
| 4 | 4.10 | 18.07 | 6.60 | 7.63 | 37.9 |
| 5 | 3.13 | 15.70 | 5.44 | 5.70 | 42.5 |
| 6 | 2.42 | 13.61 | 4.58 | 4.56 | 46.9 |
| 7 | 1.97 | 11.73 | 4.19 | 3.59 | 45.1 |
| 8 | 1.56 | 9.85 | 3.81 | 2.63 | 40.7 |