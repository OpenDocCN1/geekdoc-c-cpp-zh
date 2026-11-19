Since the formula contains a sum, we can begin by adding a new parameter s. This generates the following more general function:

$g(n, b, s) = s + \sum_{i=0}^{m-1} (d_i \cdot 10^i)$.

The decomposition should consider performing the integer division of n by b, which decreases the size of the problem by a unit. This leads to the following diagram:

| Recursive rule | Expressions |
| :--- | :--- |
| $g(n, b, s)$ | $= s + \sum_{i=0}^{m-1} (d_i \cdot 10^i)$ |
| $\parallel$ | $\parallel$ |
| $g(n//b, b, q)$ | $= q + \sum_{i=1}^{m-1} (d_i \cdot 10^{i-1}) \Rightarrow q = ?$ |

We therefore have:

$s + \sum_{i=0}^{m-1} (d_i \cdot 10^i) = q + \sum_{i=1}^{m-1} (d_i \cdot 10^{i-1})$.

If we try to solve for q we will immediately see that the solution is complex. In particular:

$q = s + d_0 + \sum_{i=1}^{m-1} d_i (10^i - 10^{i-1})$. (11.6)

However, we can notice that the formula would be considerably simpler if the sum related to the subproblem were multiplied by 10, since the sum in (11.6) would vanish. Therefore, we can include an additional parameter in order to create an even more general function, which will multiply the sum:

$h(n, b, p, s) = s + p \cdot \sum_{i=0}^{m-1} (d_i \cdot 10^i)$. (11.7)

With this new function we can form the following diagram:

| Recursive rule | Expressions |
| :--- | :--- |
| $h(n, b, p, s)$ | $= s + p \cdot \sum_{i=0}^{m-1} (d_i \cdot 10^i) \Rightarrow q = ?, r = ?$ |
| $\parallel$ | $\parallel$ |
| $h(n//b, b, r, q)$ | $= q + r \cdot \sum_{i=1}^{m-1} (d_i \cdot 10^{i-1})$ |