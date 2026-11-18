
extend the technique of multi-objective optimization in [3] to solve the particular problem of asset allocation in stock investment.

Among the multi-objective approaches that have been studied, NSGA-II proposed by Deb et al. [4] is a well-known fast and effective algorithm. In a nutshell, this method employs the so-called non-dominated sorting and crowding distance to produce satisfying solutions for multi-objectives. Non-dominated sorting is used to find the non-dominated solutions for the Pareto-optimal front. The crowding distance is used to select more significant solution from the Pareto-optimal front. For the instance of portfolio optimization, Hoklie and Zuhal [5] used Markowitz's method [11] and the two objectives of return and risk to solve the problem of multi-objective portfolio construction. They employed the GA to search for the optimal weights of the assets, which provides us with some insight to the setting of the parameters for the GA. Nonetheless, their method is not a multi-objective optimization approach in the typical sense.

On the other hand, Li and Xu [10] proposed a more sensible multi-objective portfolio selection model using fuzzy returns and quantified the return, risk, and liquidity of a portfolio to select the candidate solutions. The problem of Li and Xu's study is the dataset they used covers only four years of stock data. Consequently it is difficult to conduct convincing statistical validation for the effectiveness of their model in the highly time-varying environment often seen in the financial market.

In this study, we propose a GA methodology that extends [3], along with some modifications to make it more suitable for solving the problem of asset allocation in finance. We will compare our method with the benchmark and the canonical Markowitz model. We also employ stock datasets of twenty years of time in order to offer more evidence for the effectiveness of our approach. Before presenting our proposed method, we provide a brief description for the Markowitz model for asset allocation in the next subsection.

## 3 Markowitz's Model

The method Markowitz proposed [11] provides the investment decision for asset allocation by the expected return and risk as follows. Assume p is a portfolio. Then its return and risk can be defined by Rp and \(\sigma_p^2\) shown below:

```
\(\sigma_p^2 = \sum_{j=1}^n \sum_{k=1}^n W_j W_k \sigma_{jk}.\) (1)

\(R_p = \sum W_j R_j,\) (2)

\(\sum_{j=1}^n W_j = 1, 0 \le W_j \le 1,\)
```

where Wj is the weight of stock j, Wk is the weight of another stock k, \(\sigma_{jk}\) is the covariance between stocks j and k, n is number of stocks in the portfolio p, Rj is the expected return of stock j in p, Rp is the expected return of p, and \(\sigma_p^2\) is the expected risk of p. The model would like to find a portfolio from a set of candidates to maximize the return and minimize the risk. That is, it would do the following:

min(\sigma_p^2)
max(R_p),
for p = 1 to m,

where m is the number of candidate portfolios. In practice, high return is usually accompanied by high risk. It is hard to find a solution both with highest return and lowest risk. In this paper, we use NSGA-II to help Markowitz's model to find out better solutions. Unfortunately, Markowitz's model has some restrictions on data. For corresponding weights to stocks, Markowitz's model should be applied to data which cannot be changed. In our study, we treat stocks as stocks in the above definitions. Markowitz's model will select appropriate stocks in each sector, and then use computed weights to assign corresponding percentages of capital to the sectors.

## 4 Our Proposed Algorithm

This subsection describes our proposed methodology for stock investment. The algorithm is described in the following steps:

INPUT:
The top-ranked stocks from various sectors are picked to construct the portfolio.

OUTPUT:
The asset is allocated to each sector to construct the portfolio.

- 1. Define the format of a chromosome to represent the weights of the sectors to which the asset will be allocated. Figure 1 shows the detailed binary encoding for the weights, where the value of $W_j$ (the weight for the j-th sector) is encoded by the $l$ binary genes of $b_{W_j}^1$ to $b_{W_j}^l$.

| $b_{W_1}^1$ | ... | $b_{W_1}^l$ | $b_{W_2}^1$ | ... | $b_{W_2}^l$ | $b_{W_i}^1$ | ... | $b_{W_i}^l$ |

Fig. 1. The binary encoding of the weighting terms for the sectors

The binary representation of weights in Figure 1 can be converted into the decimal representation as shown in Figure 2 in fitness evaluation, where $i$ is the number of sectors and $W_j$ is the weight of the j-th sector.

| $W_1$ | $W_2$ | $W_3$ | ... | $W_i$ |

Fig. 2. The weights of the sectors

- 2. Generate a set of population, with each individual representing a possible set of weights for the sectors.

- 3. Define a fitness function for evaluating the chromosomes. The return A and the risk B of an asset allocation to the sectors represented by a chromosome can be defined as:

$$A = \sum_{j=1}^n W_j P_j, \quad (3)$$ $$B = \sum_{j=1}^n W_j \sigma_j, \quad (4)$$

where \(W_j\) denotes the weight of the \(j\)-th sector, \(P_j\) represents the portfolio return for the \(j\)-th sector, which is defined as the product of the average yearly return of the selected stocks in the sector, and \(\sigma_j\) is the portfolio risk for the \(j\)-th sector, which is defined as the standard deviation of the average yearly return of the selected stocks in the sector. The stocks in each sector are selected by a model proposed in [3]. Finally, in order to get higher return and lower risk, we define the fitness function for the single-objective GA in the context of asset allocation as:

$$\text{fitness} = \frac{A}{B}, \quad (5)$$

- 4. Repeat the following based on the fitness values of the chromosomes until a sufficient number of offspring are generated.

  - Select pairs of chromosomes as parents;
  - Apply crossover and mutation;
  - Replace the parents with the offspring to generate a new generation of chromosomes.

- 5. Output the final asset allocation result when the termination condition is satisfied.

## 5 Experimental Results

In this study, we use the 14 fundamental variables used in [7], and use the data of half-yearly periods ranging from 1992 to 2012 for the returns of stocks in Taiwan's stock market. In addition, we enrich the study of our proposed method using the stock data from five sectors, including the electronics industry, textile, iron and steel, electric machinery and food sectors. In order to provide a statistical validation for the effectiveness of our proposed method, we employ the technique of temporal validation as described in the following.

We split the datasets into two parts, one for training and the other for testing. That is, the first \(n\) periods of the data is used for training the models and the remaining data is used for validation of the learned models, as shown in Table 1 below to illustrate the temporal validation used here. As an example, for the half-yearly data, TV 5 means the data of June/1992 through June/1994 is used for the training and the remaining data is used for the testing.

### Table 1. Temporal validation

| TV | 199206 | 199212 | 199306 | 199312 | 199406 | ..... | 201206 | 201212 |
|---|---|---|---|---|---|---|---|---|
| 1 | training | training | training | training | training | testing | testing | testing |
| 2 | training | training | training | training | training | training | testing | testing |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 38 | training | training | training | training | training | training | training | testing |

We compare the performance discrepancy of the benchmark, Markowitz's method and our method for asset allocation. Here the benchmark means selecting all the stocks in every sector and the capital is distributed evenly to each sector. Therefore, in our experiment for the benchmark here, we will invest 20% capital for each sector. Markowitz's model will select all the stocks in each sector, and then use the computed weights to assign corresponding percentage of capital to each sector. Figures 3 and 4 provide the comparison of annualized returns among the benchmark, Markowitz's method and our method of the training and testing phases, respectively. Not surprisingly, one can see that the models acquired in the training phase significantly outperform the benchmark and Markowitz's model in all the TV's. Moreover, these trained models by our method are still able to outperform the models generated by the other two methods in all the TV's of the testing phase, thereby indicating our method is fairly robust in outperforming the other two across various configurations of temporal scenarios for the testing data. As a result, the effectiveness of our method for asset allocation can be validated through this technique of temporal validation.

![](img/207b1156b3e1975e9436d1783250becc_204_0.png)

Fig. 3. Performance comparison of benchmark, Markowitz's, and our models for the annualized return in the training phase
