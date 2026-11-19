| | x | y | u | v | z |
|---|---|---|---|---|---|---|
| u | 1 | 1 | 1 | 0 | 0 | 4 |
| v | 1 | 3 | 0 | 1 | 0 | 6 |
| | -2 | -3 | 0 | 0 | 1 | 0 |

If there are no negative numbers in the objective row, then increasing x or y will not increase z and hence we must already be at the optimal solution. This analysis is called the objective criterion. Having chosen y which we label as the entering variable, we now look at the two constraints and solve for the pivoting variables:

u = 4 - x - y       v = 6 - x - 3y.

As we increase y, we have to insure that u and v remain positive so that we remain in the feasible region of the canonical form of the problem, i.e.

u = 4 - x - y \ge 0       v = 6 - x - 3y \ge 0,

or

y \le 4 - x       y \le \frac{6 - x}{3}.

Since we have opted to increase y, the value of x remains 0 and so we have the inequalities

y \le 4   and   y \le 2.

Hence, y can be increased by no more than 2, since we must choose the smaller of the two positive numbers in order to satisfy both inequalities. By increasing y by 2, v now becomes zero, since u = 4 - x - y = 4 - 0 - 2 = 2. The variable v is called the departing variable.

There is a way to obtain this same information from our tableau. Simply form the ratios of the entries in the last column and the column corresponding to our entering variable y.

| | x | y | u | v | z | |
|---|---|---|---|---|---|---|---|
| u | 1 | 1/3 | 1 | 0 | 0 | 4 | <- 4/1 = 4 |
| v | 1 | 3 | 0 | 1 | 0 | 6 | <- 6/3 = 2 |
| | -2 | -3 | 0 | 0 | 1 | 0 | |