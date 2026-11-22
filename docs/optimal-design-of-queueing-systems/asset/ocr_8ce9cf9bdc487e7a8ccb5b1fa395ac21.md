# 7.4.5 The Price of Anarchy

So far our comparison of the socially optimal and toll-free individually optimal flow allocations has focused on the marginal cost, \(\alpha(\lambda)\), of a socially optimal allocation and the average cost (or full price), \(\pi(\lambda)\), of an individually optimal allocation, as functions of the arrival rate, \(\lambda\). We have shown how, contrary to intuition, each of these measures may increase as the waiting cost at one or more of the facilities *decreases* (Braess's Paradox). We have also exhibited an example network for which \(\alpha(\lambda) < \pi(\lambda)\) for a range of values of \(\lambda\). As a result, the socially optimal arrival rate may be *larger* than the individually optimal arrival rate in a problem with a variable arrival rate and a concave utility function (again, contrary to intuition).

For the problem with a fixed arrival rate, a question we have not yet addressed is the following: how bad (relative to the socially optimal allocation) can an individually optimal allocation be? More precisely, what is the worst-case behavior of the ratio of the total cost of an individually optimal allocation to the total cost of the socially optimal allocation? Using more colorful language: what is the “price of anarchy”? In this setting, “anarchy” means letting customers make their own route choices.

Let us begin with the formulation of the social optimization problem with a fixed arrival rate, \(\lambda\), as a constrained minimization problem (introduced at the beginning of Section 7.3):

```
\min_{\{\lambda_r, r \in R; \nu_{ij} \in J\}} \sum_{r \in R} \lambda_r \sum_{j: j \in r} G_j(\nu_j)
\text{s.t.}
\sum_{r \in R} \lambda_r = \lambda, \quad (7.25)
\sum_{r: j \in r} \lambda_r = \nu_j, \quad j \in J, \quad (7.26)
\lambda_r \ge 0, \quad r \in R. \quad (7.27)
```

Using the equality constraints, (7.26), we may rewrite the objective function as follows:

```
\sum_{r \in R} \lambda_r \sum_{j: j \in r} G_j(\nu_j) = \sum_{j \in J} \sum_{r: j \in r} \lambda_r G_j(\nu_j)
= \sum_{j \in J} \nu_j G_j(\nu_j).
```

Let \(\nu := (\nu_j, j \in J)\) and define the feasible set \(\mathcal{N}\) as the set of all \(\nu\) for which there exists a \(\lambda = (\lambda_r, r \in R)\) such that \(\nu\) and \(\lambda\) satisfy the constraints, (7.25), (7.26), and (7.27). Then the social optimization problem may be rewritten with decision variables, \(\nu = (\nu_j, j \in J)\), as follows:

```
\min_{\{\nu \in \mathcal{N}\}} C(\nu) := \sum_{j \in J} \nu_j G_j(\nu_j).
```