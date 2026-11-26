

"more extreme" than what was actually observed. Since we are comparing the outputs of two different implementations, the smaller the p-value for a particular statistic, the more confident we can be that the values of that statistic differ from one implementation to the other. By taking the minimum of the p-values for multiple statistics, we aim to make at least one of the p-values as small as possible. This allows our optimizer to make at least one of the differences in outputs between implementations as large as possible.

\( f = min \left( min_{c \in \{S,E,C\}} \left( \begin{matrix} p(peak\_hosts_{c,i}, peak\_hosts_{c,j}) \\ p(peak\_time_{c,i}, peak\_time_{c,j}) \\ p(AUC_{c,i}, AUC_{c,j}) \\ p(total\_hosts_{c,i}, total\_hosts_{c,j}) \end{matrix} \right) \right) \) (3.3)

(c is the model compartment, i and j are the implementations, p(x,y) is the p-value of the Kolmogorov–Smirnov test for x and y)

It is important the optimization technique we use is sufficiently robust to cope with stochastic noise. Covariance Matrix Adaptation Evolution Strategy (CMA-ES) [130] is a population-based technique, so does not get stuck in a local optimum as often as other techniques (e.g., 1+1-ES). CMA-ES adapts the search distribution at the same time as the candidate solutions, to locate the global optimum more efficiently. It can solve difficult optimization problems (including non-linear fitness landscapes) without manual parameter tuning. In a recent black-box comparison study with 25 benchmark functions, CMA-ES outperformed other optimization algorithms in terms of the number of function evaluations before the global optimum value was reached [132].

Evolution strategies differ from some genetic algorithms in that they optimize numerical values rather than bit strings and focus on mutation over recombination [153]. Evolution strategies optimize numerical values through Gaussian adaptation. Gaussian adaptation is a suitable mechanism for generating new candidate solutions because it favors values close to the old ones, but still allows exploration of values further away. CMA-ES represents the search neighborhood using a multivariate Gaussian distribution [130]. Compared with the univariate approach, multiple dimensions of variance allow the search to adapt more precisely to the underlying fitness landscape. A covariance matrix is used to represent the shape of the distribution and a scaling factor to represent its size. CMA-ES adjusts the size and shape of the distribution according to pairwise dependencies in the covariance matrix [130].

Algorithm 1 describes how model parameters \(\alpha\), \(\beta\) and \(\epsilon\) are optimized, starting with an initial mean \(\hat{\alpha}, \hat{\beta}, \hat{\epsilon}\) and standard deviation \(\sigma\). As per the advice of Hansen [131], we scale parameters to the range [0, 10], with initial mean 5 and \(\sigma = 2\). We also specify the number of new parameter sets to generate at each iteration \(\lambda\) and how many times to run each set on each implementation \(n\). The covariance matrix \(cov\) is initially set to the identity matrix, as we do not presume any prior relationships. However, this is automatically updated (along with the means and standard deviation), to maximize the likelihood of previously successful search steps and candidate solutions. We generate time series $t_1$ and $t_2$ from model implementations $M1$ and $M2$, then characterize them using the peak hosts $ph$, peak time $pt$ and area under the curve $auc$ statistics, along with the total number of hosts $th$.

## 3.5.3 Experimental Methodology

We identified differences between the two implementations of the $SECI$ HLB model by applying search-based optimization to minimize the p-values for the Kolmogorov–Smirnov tests of various statistics (AUC, peak time, peak hosts and total hosts). In other words, we maximized the differences between the distribution of time series for each implementation. We performed experiments on a landscape of 2000 hosts, spatially distributed to represent part of a commercial plantation in Florida (the dataset used by M1 [146]). This therefore represents a real-world test of our optimization technique.

We allow our search-based optimization technique 40 iterations in each trial and we ran 50 trials in total. This number of iterations was chosen because we found that on average this meant that each trial took approximately one hour on the desktop computer we used to perform the experiments (Intel Core i7, 8GB of memory). We consider this a reasonable amount of time for a computational modeller to wait for the results. Each test case (set of input parameters) is run 100 times to address stochasticity. Test cases are generated within the range [0,20] for $\alpha$, [0,100] for $\beta$ and [0,0.1] for $\epsilon$, in line with those used by [146]. We then used the results of our tests to identify statistically differences in the time series output by the two implementations (M1 and M2). This information was used as a guide to help us inspect the code for the reasons behind these differences in output behavior.

Although the differences identified by our technique cannot be considered a measure of test coverage, they serve as case studies for the ways in which our technique can be used. If conditions are the same (i.e. same programs, same coverage metric), test coverage could be used to compare techniques. However, since the programs under test in this chapter are highly specialized, and there are unlikely to be any other publications on testing them, we felt it would be more helpful to the reader to present them as case studies.

## 3.5.4 Differences Discovered

We ran our search-based technique 50 times and investigated the reasons for the significant differences we observed in the output of M1 and M2. Each time we found the cause of a difference, we modified the code to make M1 and M2 give the same result. In many cases, we believe the differences we found were linked to the same cause because when we changed the code these differences disappeared. Details are provided of four unique differences we identified between M1 and M2, which we believe to have been the cause of

### Algorithm 1 Optimizing model parameters (\(\alpha, \beta, \epsilon\))

```
Input: \(\alpha, \tilde{\beta}, \epsilon, \sigma, \lambda, n\)
repeat
   cov \(\leftarrow\) identity matrix
   \(f \leftarrow \{ \}\)
   for \(i \in \{1 \dots \lambda\}\) do
     \((\alpha_i, \tilde{\beta}_i, \epsilon_i) \leftarrow \mathcal{N}((\tilde{\alpha}, \tilde{\beta}, \tilde{\epsilon}), \sigma^2 cov)\)
     \(\{s_{(S,E,C) \times (p, ph, p, auc), th}\} \leftarrow \{ \}\)
     for \(j \in \{1 \dots n\}\) do
       \(t_1 \leftarrow M1(\alpha_i, \tilde{\beta}_i, \epsilon_i)\)
       \(t_2 \leftarrow M2(\alpha_i, \tilde{\beta}_i, \epsilon_i)\)
       for \(k \in \{S, E, C\}\) do
         \(s_{k, ph}, append(max(t_{1,k}), max(t_{2,k}))\)
         \(s_{k, pt}, append(argmax(t_{1,k}), argmax(t_{2,k}))\)
         \(s_{k, auc}, append(sum(t_{1,k}), sum(t_{2,k}))\)
       end for
       \(s_{th}, append(\sum_{k \in \{S, E, C\}} sum(t_{1,k}), \sum_{k \in \{S, E, C\}} sum(t_{2,k}))\)
     end for
     \(f.append(min(ks\_test(\{s_{(S,E,C) \times (ph, p, auc), th\}))))\)
   end for
   sort \(\{\alpha_i, \tilde{\beta}_i, \epsilon_i\}\) with respect to \(\{f_i\}\)
   update \(\tilde{\alpha}, \tilde{\beta}, \tilde{\epsilon}, \sigma\) and cov
until stopping condition met
```

the differences shown in output we observed. The parameter values used to find these differences are shown in Table 3.1 and the p-values of the Kolmogorov–Smirnov test on 100 time series for each difference are shown in Table 3.2.

While M1 and M2 should behave identically in theory, running the same simulations on both was in practice complicated by each model having different additional features, parameterization, and input/output formats. We emphasize the differences described below do not invalidate the results or conclusions of [146] or [123]. Rather, they highlight that two theoretically

| Parameter | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| \(\alpha\) | 11.801 | 18.087 | 7.270 | 2.139 |
| \(\beta\) | 31.744 | 998.182 | 449.415 | 179.576 |
| \(\epsilon\) | 0.013 | 0.090 | 0.086 | \(5.124 \times 10^{-6}\) |

