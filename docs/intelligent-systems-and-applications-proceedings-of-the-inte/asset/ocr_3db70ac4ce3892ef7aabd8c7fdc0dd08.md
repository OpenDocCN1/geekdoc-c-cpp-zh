+   2. Generate a set of population, with each individual representing a possible set of weights for the sectors.

+   3. Define a fitness function for evaluating the chromosomes. The return A and the risk B of an asset allocation to the sectors represented by a chromosome can be defined as:

$$A = \sum_{j=1}^n W_j P_j, \quad (3)$$ $$B = \sum_{j=1}^n W_j \sigma_j, \quad (4)$$

where \(W_j\) denotes the weight of the \(j\)-th sector, \(P_j\) represents the portfolio return for the \(j\)-th sector, which is defined as the product of the average yearly return of the selected stocks in the sector, and \(\sigma_j\) is the portfolio risk for the \(j\)-th sector, which is defined as the standard deviation of the average yearly return of the selected stocks in the sector. The stocks in each sector are selected by a model proposed in [3]. Finally, in order to get higher return and lower risk, we define the fitness function for the single-objective GA in the context of asset allocation as:

$$\text{fitness} = \frac{A}{B}, \quad (5)$$

+   4. Repeat the following based on the fitness values of the chromosomes until a sufficient number of offspring are generated.

+   - Select pairs of chromosomes as parents;
+   - Apply crossover and mutation;
+   - Replace the parents with the offspring to generate a new generation of chromosomes.

+   5. Output the final asset allocation result when the termination condition is satisfied.

# 5 Experimental Results

In this study, we use the 14 fundamental variables used in [7], and use the data of half-yearly periods ranging from 1992 to 2012 for the returns of stocks in Taiwan's stock market. In addition, we enrich the study of our proposed method using the stock data from five sectors, including the electronics industry, textile, iron and steel, electric machinery and food sectors. In order to provide a statistical validation for the effectiveness of our proposed method, we employ the technique of temporal validation as described in the following.

We split the datasets into two parts, one for training and the other for testing. That is, the first \(n\) periods of the data is used for training the models and the remaining data is used for validation of the learned models, as shown in Table 1 below to illustrate the temporal validation used here. As an example, for the half-yearly data, TV 5 means the data of June/1992 through June/1994 is used for the training and the remaining data is used for the testing.