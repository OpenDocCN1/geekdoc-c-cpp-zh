let W = # of Satisfied clauses where
we set x_i = T if y_i = 1
& x_i = F if y_i = 0.

let W_j = { 1 if clause G_j is satisfied
0 if not.

Then, W = \sum_{j=1}^m W_j

Lemma: For G_j with k literals,
E[W_j] >= \beta_k \hat{z}_j^* where \beta_k := 1 - (1 - 1/k)^k

Note, \beta_k = 1 - (1 - 1/k)^k >= 1 - 1/e for k >= 1

Since 1 - 1/k <= e^{-1/k}
so: (1 - 1/k)^k <= 1/e