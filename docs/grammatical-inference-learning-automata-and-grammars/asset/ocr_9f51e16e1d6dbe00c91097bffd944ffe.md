```
Algorithm 5.10: OUTSIDE.
Data: a PCFG G = < V, Sigma, R, P, N_1 > in quadratic normal form, with
V = {N_1, ..., N_|V|}, string u = a_1 a_2 ... a_n
Result: the probabilities O[i][j][k] = P_RG(a_1 ... a_j N_i a_k ... a_n)
for j : 0 <= k <= n + 1 do
  for k : j + 1 <= k <= n + 1 do
    for i : 1 <= i <= |V| do O[i][j][k] <- 0
  end
end
O[1][0][n + 1] <- 1;
for e : 0 <= e <= n do
  for j : 1 <= j <= n - e do
    k <- n + 1 - j + e;
    for (N_i, N_i1, N_i2) in R do
      for s : j <= s <= k do
        O[i][j][k] <- O[i][j][s] + P(N_i, N_i1, N_i2) . O[i1][j][k] . I[i2][s][k - 1];
        O[i2][s][k] <- O[i2][s][k] + P(N_i, N_i1, N_i2) . I[i1][j + 1][s] . O[i][j][k]
      end
    end
  end
end
return O
```

# 5.4 Distances between two distributions

There are a number of reasons for wanting to measure a distance between two distributions:

+   - In a testing situation where we want to compare two resulting PFAs obtained by two different algorithms, we may want to measure the distance towards some ideal target.
+   - In a learning algorithm, one option may be to decide upon merging two nodes of an automaton. For this to make sense we want to be able to say that the distributions at the nodes (taking each state as the initial state of the automaton) are close.
+   - There may be situations where we are faced by various candidate models, each describing a particular distribution. Some sort of nearest neighbour approach may then be of use, if we can measure a distance between distributions.
+   - The relationship between distances and kernels can also be explored. An attractive idea is to relate distances and kernels over distributions.

Defining similarity measures between distributions is the most natural way of comparing them. Even if the question of exact equivalence (discussed in Section 5.4.1) is of interest, in practical cases we wish to know if the distributions are close or not. In tasks involving