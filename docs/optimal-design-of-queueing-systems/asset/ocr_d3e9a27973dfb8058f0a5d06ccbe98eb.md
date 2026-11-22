model of Chapter 4, replacing the single service facility is replaced by a network of facilities. Much of the analysis and many of the results from Chapter 4 apply to this more general setting. In fact, by appropriately defining a total waiting cost function, \( G_i(\lambda) \), and a total toll, \( \hat{\delta}_i \), for class \( i \), we can regard the network model as a special case of the general multiclass, single-facility model of Section 4.1 of Chapter 4.

```
\(\hat{G}_i(\lambda) := \sum_{j \in \xi_i} G_{ij}(\nu_j) , \quad (8.30)\)

\(\hat{\delta}_i := \xi_i + \sum_{j \in \xi_i} \delta_j , \quad (8.31)\)
```

where \( \Lambda = (\lambda_i, i \in M) \) and \( \nu_j = \sum_{i \in J: \lambda_i} \lambda_i, j \in J \). Then the full price for each entering job of class i is

```
\(\pi_i = \hat{\delta}_i + \hat{G}_i(\Lambda) ,\)
```

which takes the same form as the full price for a general multiclass, single-facility model as defined in Section 4.1 of Chapter 4. In effect, we are treating the network as a kind of “super” facility. We can do this because the single-facility model of Section 4.1 of Chapter 4 allows the waiting cost for each class to depend on the entire arrival-rate vector, \( \lambda \).

# 8.2.1 Individually Optimal Arrival Rates

Let \( \lambda^* = (\lambda_i^*, i \in M) \) denote the individually optimal vector of arrival rates. The equilibrium conditions satisfied by \( \lambda^* \) are:

```
\( U'_i(\lambda_i) \le \xi_i + \sum_{j \in \xi_i} (\delta_j + G_{ij}(\nu_j)) , \quad (8.32) \)

\( U'_i(\lambda_i) = \xi_i + \sum_{j \in \xi_i} (\delta_j + G_{ij}(\nu_j)) , \text{ if } \lambda_i > 0 , \quad (8.33) \)

\( \nu_j = \sum_{i \in J: \xi_i} \lambda_i , \quad (8.34) \)

\( \lambda_i \ge 0 , \ i \in M . \quad (8.35) \)
```

As remarked above, these conditions have a unique solution, provided the assumptions of Theorem 8.1 hold, since the model with fixed routes is a special case of the general model.