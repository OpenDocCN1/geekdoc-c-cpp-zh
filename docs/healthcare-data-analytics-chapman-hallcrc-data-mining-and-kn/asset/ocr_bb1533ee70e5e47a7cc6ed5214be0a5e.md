# TABLE 15.2: Regression Coefficients for the “Length of Stay” Model

| | Estimate | Std. Error | t value | Pr(>|t|) |
|---|---|---|---|---|
| (Intercept) | 0.1759 | 0.0889 | 1.98 | 0.0481 |
| sexF | -0.0049 | 0.1002 | -0.05 | 0.9610 |
| sexM | -0.1198 | 0.1007 | -1.19 | 0.2342 |
| pay.src09 | 0.0101 | 0.0470 | 0.21 | 0.8302 |
| pay.src12 | -0.1005 | 0.1489 | -0.67 | 0.4999 |
| city.src12 | -0.1015 | 0.1839 | 0.55 | 0.5813 |
| cityAllen | 0.0666 | 0.2703 | 0.25 | 0.8053 |
| cityArlington | 0.2729 | 0.2471 | 1.10 | 0.2696 |
| cityCarrollton | 0.1263 | 0.1473 | 0.86 | 0.3913 |
| cityCedar Hill | 0.1475 | 0.3080 | 0.48 | 0.6321 |
| cityCorsicana | 0.0715 | 0.3239 | 0.22 | 0.8253 |
| cityDallas | 0.0812 | 0.1327 | 0.61 | 0.5405 |
| cityDesoto | -0.7054 | 0.2072 | -3.40 | 0.0007 |
| cityDuncanville | -0.1657 | 0.2241 | -0.74 | 0.4597 |
| cityEnnis | 0.2673 | 0.3240 | 0.82 | 0.4096 |
| cityEuless | -0.3476 | 0.3082 | -1.13 | 0.2596 |
| cityGarland | 0.1374 | 0.1394 | 0.99 | 0.3245 |
| cityGrand Prairie | 0.1048 | 0.1459 | 0.72 | 0.4727 |
| cityGrapevine | 0.1929 | 0.3081 | 0.63 | 0.5314 |
| cityIrving | 0.0394 | 0.1363 | 0.29 | 0.7725 |
| cityKaufman | 0.1290 | 0.2472 | 0.52 | 0.6019 |
| cityLancaster | 0.0443 | 0.2645 | 0.17 | 0.8670 |
| cityLewisville | 0.0153 | 0.2196 | 0.07 | 0.9444 |
| cityMesquite | 0.0999 | 0.1498 | 0.67 | 0.5052 |
| cityPlano | 0.1227 | 0.1593 | 0.77 | 0.4414 |
| cityRed Oak | 0.3240 | 0.3241 | 1.00 | 0.3176 |
| cityRichardson | 0.1738 | 0.1748 | 0.99 | 0.3203 |
| cityRockwall | -0.0763 | 0.2240 | -0.34 | 0.7333 |
| cityRowlett | 0.1025 | 0.2343 | 0.44 | 0.6618 |
| citySeagoville | 0.1107 | 0.2647 | 0.42 | 0.6760 |
| cityThe Colony | -0.1469 | 0.3241 | -0.45 | 0.6504 |
| cityWylie | 0.0960 | 0.2241 | 0.43 | 0.6684 |
| totalLcharges | 0.0008 | 0.0000 | 48.54 | 0.0000 |

joint distribution, PeGS utilizes Gibbs sampling as follows:

```
sex ~ Pr(sex | payment source, address, los, charges)
payment source ~ Pr(payment source | sex, address, los, charges)
address ~ Pr(address | sex, address, los, charges)
los ~ Pr(los | sex, payment source, address, charges)
charges ~ Pr(charges | sex, payment source, address, los)
```

A sample from this iterative sampling scheme asymptotically converges to the sample from the original joint distribution. To satisfy ε-differential privacy, each conditional distribution is now perturbed