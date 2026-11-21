| A | B1 | B2 | ... | Bj | Row Sum |
|---|---|---|---|---|---|
| A1 | N11 | N12 | ... | N1J | R1 |
| A2 | N21 | N22 | ... | N2J | R2 |
| ... | ... | ... | ... | ... | ... |
| AI | NI1 | NI2 | ... | NIJ | RI |
| Column sum | C1 | C2 | ... | CJ | n |

with observed value \(n_{ij}\). Also, let \(p_{ij}\) denote the probability that a randomly selected individual from some population is classified by the \(i\)th level of \(A\), and the \(j\)th level of \(B\). The \(N_{ij}\) are multinomial random variables with \(\text{E}[N_{ij}] = np_{ij}\). (See Section B.2 for more information on the multinomial distribution.)

The row and column sums of the contingency table (Table 3.6) are

\(R_i = \sum_{j=1}^J N_{ij} \quad \text{and} \quad C_j = \sum_{i=1}^I N_{ij}.\)

In addition, let

\(p_{i\cdot} = \sum_{j=1}^J p_{ij} \quad \text{and} \quad p_{\cdot j} = \sum_{i=1}^I p_{ij}\)

denote the marginal probabilities; for example, \(p_{1\cdot}\) is the population proportion in the first row. Clearly,

\(\sum_{i=1}^I p_{i\cdot} = \sum_{j=1}^J p_{\cdot j} = 1.\)

The hypotheses to test whether or not the categorical variables are independent is given by

\(H_0: p_{ij} = p_{i\cdot} p_{\cdot j}, \quad i = 1, 2, \dots, I, \quad j = 1, 2, \dots, J,\)
\(H_A: p_{ij} \neq p_{i\cdot} p_{\cdot j} \quad \text{for some } i, j.\)

Now, \(p_{i\cdot}\) and \(p_{\cdot j}, i = 1, 2, \dots, I; j = 1, 2, \dots, J,\) are unknown, but it seems reasonable to estimate them by the sample proportions

\(\hat{p}_{i\cdot} = \frac{R_i}{n} \quad \text{and} \quad \hat{p}_{\cdot j} = \frac{C_j}{n}.\)

Thus, an estimate of the expected value of \(N_{ij}\) is

\(\hat{\text{E}}[N_{ij}] = n \hat{p}_{i\cdot} \hat{p}_{\cdot j} = n \frac{R_i}{n} \frac{C_j}{n} = \frac{R_i C_j}{n}.\)