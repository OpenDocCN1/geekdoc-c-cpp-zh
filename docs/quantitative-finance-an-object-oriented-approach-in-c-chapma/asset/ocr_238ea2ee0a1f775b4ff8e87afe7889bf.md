| Paths | MC price | 95% conf. bounds | | MC price | 95% conf. bounds |
|---|---|---|---|---|---|
| 102400 | 23.7961 | 23.6361 | 23.9561 | 23.785 | 23.6273 | 23.9426 |
| 204800 | 23.8334 | 23.7203 | 23.9465 | 23.843 | 23.7314 | 23.9546 |
| 409600 | 23.8937 | 23.8135 | 23.9739 | 23.8906 | 23.8115 | 23.9697 |
| 819200 | 23.8621 | 23.8054 | 23.9189 | 23.8585 | 23.8025 | 23.9144 |
| 1638400 | 23.8456 | 23.8054 | 23.8857 | 23.8395 | 23.7999 | 23.8791 |
| 3276800 | 23.829 | 23.8006 | 23.8574 | 23.8295 | 23.8015 | 23.8575 |
| 6553600 | 23.8445 | 23.8244 | 23.8646 | 23.8404 | 23.8206 | 23.8602 |
| 13107200 | 23.859 | 23.8448 | 23.8732 | 23.8596 | 23.8456 | 23.8736 |

| Paths | MC price | 95% conf. bounds | | MC price | 95% conf. bounds |
|---|---|---|---|---|---|
| 102400 | 17.8089 | 17.696 | 17.9218 | 17.9196 | 17.8091 | 18.0301 |
| 204800 | 17.818 | 17.7382 | 17.8977 | 17.9389 | 17.8607 | 18.017 |
| 409600 | 17.8567 | 17.8002 | 17.9132 | 17.9679 | 17.9125 | 18.0232 |
| 819200 | 17.8272 | 17.7872 | 17.8672 | 17.9509 | 17.9117 | 17.9901 |
| 1638400 | 17.8288 | 17.8005 | 17.8571 | 17.949 | 17.9213 | 17.9767 |
| 3276800 | 17.8182 | 17.7982 | 17.8382 | 17.9456 | 17.926 | 17.9652 |
| 6553600 | 17.8266 | 17.8125 | 17.8408 | 17.953 | 17.9392 | 17.9669 |
| 13107200 | 17.8348 | 17.8248 | 17.8448 | 17.9609 | 17.9511 | 17.9707 |

Table 7.6 Monte Carlo estimates for the price of an American Margrabe option using RegressionExerciseBoundary, polynomial basis functions up to degree 2, with and without the European Margrabe option with the same maturity included as one of the basis functions. Further inputs: initial stock prices 100 and 105, strike factor 1.02 (i.e. strike = 1.02 * 100/105), continuously compounded interest rate 5%, time to maturity 2.5 years, volatilities 30% and 45%, instantaneous correlation between asset dynamics 0.5, continuously compounded dividend yields 7% and 2%. Time line refinement: 10. Number of "training paths" to estimate exercise boundary: 100,000.

the "continuation value" of the American put. Numerical experiments bear this out: For a sufficiently large number of simulations, Table 7.5 shows the Monte Carlo price for the American put to be significantly higher when the European put is included as one of the basis functions.

In general it makes sense to include the price of the option without early exercise (when this is available in closed form) as one of the basis functions for the regression of the continuation value. LSMCMargrabe.cpp on the website implements this for the option to exchange one (risky) asset for another — all