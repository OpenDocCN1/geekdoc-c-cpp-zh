
its variance obtained from the ith synthetic dataset. Then, valid inferences on Q can be obtained as follows:

```
\(\bar{q}_K = \sum_{i=1}^K q_i / K\)
\(T_s = (1 + \frac{1}{K})b_K - \bar{v}_K\)
```

where \(b_K = \sum_{i=1}^K (q_i - \bar{q}_K)^2 / (K - 1)\) and \(\bar{v}_K = \sum_{i=1}^K v_i / K\). These two quantities \(\bar{q}_K\) and \(T_s\) estimate the original Q and the variance from sampling.

For our Texas inpatient example, we fit simple imputation models based on linear regression. Note that, in theory, multiple imputation for fully/partially synthetic data requires sampling from predictive posterior distributions, and our approach can be viewed as a pseudo-multiple imputation implementation.3 We build two regression models for length of stay and total charges, respectively. The other three variables—sex, payment source, and address—are categorical variables, and can also be modeled using generalized linear models, but we skip the process since (1) the goodness of fit of the fitted generalized linear models are poorly measured, and (2) these three variables are already k-anonymized. Specifically, for the two numeric variables, we build regression models as follows:

```
length of stay ~ sex + payment source + city + total charges
total charges ~ sex + payment source + city + length of stay (los)
```

We estimate regression coefficients and residual variances shown in Table 15.2 (length of stay) and Table 15.3 (total charges). As can be seen, the length of stay variable is primarily determined by the total charges variable, and vice versa. Interestingly, the total charges is slightly affected by the city variable e.g., see, the coefficients of cityDesoto and cityPlano. Male infants generally cost more, since many of them receive circumcision. Figure 15.8 shows the goodness of fit of the regression models: the fitted values (y-axis) and the original values (x-axis). From the fitted data, synthetic data can be obtained by adding Gaussian noise with the estimated residual variances.

## 15.3.3 PeGS: Perturbed Gibbs Sampler

The two competing requirements for public use data also apply to synthetic data disclosure. Synthetic data need to be accurate enough to answer relevant statistical queries without revealing private information to third parties. Statistical properties of synthetic data are primarily determined by imputation models [45], and models that are too accurate tend to leak private information [1].

The disclosure risks of multiply imputed synthetic datasets are typically measured after synthetic datasets are generated, i.e., using post hoc risk analysis. Multiple imputation is a general imputation methodology, and the choice of posterior model is usually up to statisticians. This flexibility makes it difficult to apply and analyze rigorous privacy measures, such as differential and l-diversity, in a unified framework. Park and Ghosh (2014) were able to address this limitation by deriving the relationship between the amount of Laplace smoothing and privacy measures (\(\epsilon\) in differential privacy and 1/m-diversity) using a simple non-parametric model. They then directly incorporated these privacy measures in the synthesizing process, guaranteeing the desired level of privacy for synthetic data.

The resulting Perturbed Gibbs Sampler (PeGS) is a practical multidimensional categorical data synthesizer that satisfies \(\epsilon\)-differential privacy. It can handle multidimensional data that are not practical to be represented as contingency tables. In our example, to sample from a multi-dimensional

### TABLE 15.2: Regression Coefficients for the “Length of Stay” Model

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

| | Estimate | Std. Error | t value | Pr(>|t|) |
|---|---|---|---|---|
| (Intercept) | 359.1373 | 91.9207 | 3.91 | 0.0001 |
| sexF | 27.3817 | 103.9231 | 0.26 | 0.7922 |
| sexM | 174.8796 | 104.3848 | 1.68 | 0.0941 |
| pay.src09 | -48.5822 | 48.7065 | -1.00 | 0.3187 |
| pay.src12 | 95.4214 | 154.4706 | 0.62 | 0.5368 |
| city.Addison | -234.4290 | 190.7568 | -1.23 | 0.2193 |
| city.Allen | -174.5079 | 280.3842 | -0.62 | 0.5338 |
| city.Arlington | -297.4287 | 256.3879 | -1.16 | 0.2462 |
| city.Carrollton | -159.3104 | 152.7674 | -1.04 | 0.2972 |
| city.Cedar Hill | -112.9648 | 319.5768 | -0.35 | 0.7238 |
| city.Corsicana | -201.8896 | 336.0570 | -0.60 | 0.5481 |
| city.Dallas | -175.0181 | 137.5925 | -1.27 | 0.2036 |
| city.Desoto | 897.3799 | 214.5596 | 4.18 | 0.0000 |
| city.Duncanville | -76.4373 | 232.5305 | -0.33 | 0.7424 |
| city.Ennis | -287.8444 | 336.1882 | -0.86 | 0.3920 |
| city.Euless | 35.7392 | 319.8752 | 0.11 | 0.9111 |
| city.Garland | -196.9284 | 144.5687 | -1.36 | 0.1734 |
| city.Grand Prairie | -98.2934 | 151.3952 | -0.65 | 0.5163 |
| city.Grapevine | -341.1746 | 319.5782 | -1.07 | 0.2859 |
| city.Irving | -192.8540 | 141.3302 | -1.36 | 0.1726 |
| city.Kaufman | -275.6385 | 256.4033 | -1.08 | 0.2825 |
| city.Lancaster | -64.9637 | 274.4042 | -0.24 | 0.8129 |
| city.Lewisville | -118.7260 | 227.8391 | -0.52 | 0.6024 |
| city.Mesquite | -204.3538 | 155.3656 | -1.32 | 0.1886 |
| city.Plano | -264.5943 | 165.1621 | -1.60 | 0.1094 |
| city.Red Oak | -535.2229 | 336.0570 | -1.59 | 0.1115 |
| city.Richardson | -226.1209 | 181.3205 | -1.25 | 0.2126 |
| city.Rockwall | -67.1545 | 232.4419 | -0.29 | 0.7727 |
| city.Rowlett | -312.5497 | 243.0179 | -1.29 | 0.1986 |
| city.Sachse | -249.3875 | 274.6011 | -0.91 | 0.3639 |
| city.The Colony | -77.5973 | 336.3026 | -0.23 | 0.8176 |
| city.Wylie | -231.5758 | 232.4009 | -1.00 | 0.3192 |
| los | 815.3706 | 16.7967 | 48.54 | 0.0000 |

by a derived privacy parameter \(\alpha = f(\epsilon)\), resulting in:

```
sex ~ Pr(sex | payment source, address, los, charges)
payment source ~ Pr(payment source | sex, address, los, charges)
address ~ Pr(address | sex, address, los, charges)
los ~ Pr(los | sex, payment source, address, charges)
charges ~ Pr(charges | sex, payment source, address, los)
```

The samples from this iterative mechanism satisfies \(\epsilon\)-differential privacy. Figure 15.9 shows the overall algorithmic steps of PeGS. The statistical building blocks refer to the estimated conditional distributions, the noise injection step is basically Pr \(\rightarrow\) Pr\(_{ta}\), and finally the synthesis step is the illustrated Gibbs sampling procedure.

Differential privacy [19] is a mathematical measure of privacy that quantifies disclosure risks
