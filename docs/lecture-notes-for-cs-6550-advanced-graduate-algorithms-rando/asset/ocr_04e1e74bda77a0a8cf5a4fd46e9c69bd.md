```
M \leftarrow \max_{i \in I} v_i
\mu \leftarrow \epsilon M / n
v'_i \leftarrow \lfloor v_i / \mu \rfloor \text{ for all } i \in I
\text{Run Algorithm 3.1 for knapsack instance with values } v'_i
```

# Algorithm 3.2: An approximation scheme for the knapsack problem.

on OPT, since one possible solution is to pack the most valuable item in the knapsack by itself. Thus, it makes sense to set \(\mu\) so that \(n\mu = \epsilon M\) or, in other words, to set \(\mu = \epsilon M/n\).

Note that with the modified values, \(V' = \sum_{i=1}^n v'_i = \sum_{i=1}^n \lfloor \frac{v_i}{\epsilon M/n} \rfloor = O(n^2/\epsilon)\). Thus, the running time of the algorithm is \(O(n \min(B, V')) = O(n^3/\epsilon)\) and is bounded by a polynomial in \(1/\epsilon\). We can now prove that the algorithm returns a solution whose value is at least \((1 - \epsilon)\) times the value of an optimal solution.

# Theorem 3.5: Algorithm 3.2 is a fully polynomial-time approximation scheme for the knapsack problem.

Proof. We need to show that the algorithm returns a solution whose value is at least \((1 - \epsilon)\) times the value of an optimal solution. Let \(S\) be the set of items returned by the algorithm. Let \(O\) be an optimal set of items. Certainly \(M \le \text{OPT}\), since one possible solution is to put the most valuable item in a knapsack by itself. Furthermore, by the definition of \(v'_i\), \(\mu v'_i \le v_i \le \mu(v'_i+1)\), so that \(\mu v'_i \ge v_i - \mu\). Applying the definitions of the rounded data, along with the fact that \(S\) is an optimal solution for the values \(v'_i\), we can derive the following chain of inequalities:

```
\sum_{i \in S} v_i \ge \mu \sum_{i \in S} v'_i
\ge \mu \sum_{i \in O} v'_i
\ge \sum_{i \in O} v_i - O|\mu
\ge \sum_{i \in O} v_i - n\mu
= \sum_{i \in O} v_i - \epsilon M
\ge \text{OPT} - \epsilon \text{OPT} = (1 - \epsilon) \text{OPT} .
```

# 3.2 Scheduling jobs on identical parallel machines

We return to the problem of scheduling a collection of \(n\) jobs on \(m\) identical parallel machines; in Section 2.3 we presented a result that by first sorting the jobs in order of non-increasing processing requirement, and then using a list scheduling rule, we find a schedule of length guaranteed to be at most 4/3 times the optimum. In this section, we will show that this result contains the seeds of a polynomial-time approximation scheme: for any given value of \(\rho > 1\), we give an algorithm that runs in polynomial time and finds a solution of objective function value at most \(\rho\) times the optimal value.