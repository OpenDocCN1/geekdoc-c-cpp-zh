of Anarchy. The examples we presented to illustrate Braess's Paradox are, of course, valid in the context of a multiclass network of queues, since a single-class network is a special case of a multiclass network.

We now show how the results concerning the Price of Anarchy extend to multiclass networks.

# 8.1.5.1 Price of Anarchy

Suppose the total arrival rate, \(\lambda_i\), is fixed for each class \(i \in M\). As in the case of a single-class network, we begin with the formulation of the social optimization problem with fixed class arrival rates, \(\lambda_i, i \in M\), as a constrained minimization problem:

```
\begin{aligned}
\min_{\{\lambda_{ir}, i \in M, r \in R_i, \nu_j, j \in J\}} & \sum_{i \in M} \sum_{r \in R_i} \lambda_{ir} \sum_{j \in J} G_{ij}(\nu_j) \\
\text{s.t.} & \sum_{r \in R} \lambda_{ir} = \lambda_i, \quad i \in M, \\
& \nu_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, \\
& \lambda_{ir} \ge 0, \quad i \in M, \quad r \in R_i.
\end{aligned}
```

Now define

```
\(\nu_{ij} := \sum_{r \in R_i: j \in r} \lambda_{ir}, \quad i \in M, \quad j \in J. \quad (8.23)\)
```

Thus, \(\nu_{ij}\) is the total class-flow at facility \(j\). (Note that \(\nu_{ij} = 0\) if there is no route \(r \in R_i\) that uses facility \(j\).) Using this definition, we can rewrite the above maximization problem in equivalent form as

```
\begin{aligned}
\min_{\{\lambda_{ir}, i \in M, r \in R_i, \nu_{ij}, i \in M, j \in J\}} & \sum_{j \in J} \sum_{i \in M} \nu_{ij} G_{ij}(\nu_j) \\
\text{s.t.} & \sum_{r \in R} \lambda_{ir} = \lambda_i, \quad i \in M, \quad (8.24) \\
& \nu_{ij} = \sum_{r \in R_i: j \in r} \lambda_{ir}, \quad (8.25) \\
& \lambda_{ir} \ge 0, \quad i \in M, \quad r \in R_t, \quad (8.26)
\end{aligned}
```

with \(\nu_j = \sum_{i \in M} \nu_{ij}, j \in J\). Let \(\nu := (\nu_{ij}, i \in M, j \in J)\) and define the feasible set \(\mathcal{N}\) as the set of all \(\nu\) for which there exists a \(\lambda = (\lambda_{ir}, i \in M, r \in R_i)\) such that \(\nu\) and \(\lambda\) satisfy the constraints, (8.24), (8.25), and (8.26). (Note the difference between the definitions of \(\nu\) and \(\lambda\) here and in Section 7.4.5 in Chapter 7.) Then the social optimization problem may be rewritten with decision variables, \(\nu = (\nu_{ij}, i \in M, j \in J)\), as

```
\(\min_{\{\nu \in \mathcal{N}\}} C(\nu) := \sum_{j \in J} \sum_{i \in M} \nu_{ij} G_{ij}(\nu_j),\)
```