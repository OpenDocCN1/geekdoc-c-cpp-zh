

| | x | y | u | v | z | |
|---|---|---|---|---|---|---|
| u | 1 | 1 | 1 | 0 | 0 | 4 | |
| v | 1 | 3 | 0 | 1 | 0 | 6 | |
| | -2 | -3 | 0 | 0 | 1 | 0 | |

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

| | x | y | u | v | z | | |
|---|---|---|---|---|---|---|---|
| u | 1 | 1/3 | 1 | 0 | 0 | 4 | <- 4/1 = 4 |
| v | 1 | 3 | 0 | 1 | 0 | 6 | <- 6/3 = 2 |
| | -2 | -3 | 0 | 0 | 1 | 0 | |

We then choose the smaller of the two ratios to decide how much to increase the entering variable. We only choose from the positive ratios and if all the ratios turn out to be non-positive (including an undefined ratio in which we are dividing by zero), then we must conclude that the linear programming problem we have no solution. For instance, take the case where all the ratios were negative. Suppose the first constraint were x - y + u = 4 and as before we had selected y as the entering variable. The ratio in this case would be 4 / -1 = -4 < 0. Solving again for the slack variable and setting x = 0, u = 4 - x + y = 4 + y >= 0 so we get the condition that y >= -4. Now this puts no restriction on y at all, since we are increasing its value which began at zero. This in turn would put no restriction on how large z could be. Hence, there would be no finite maximal value and therefore the linear programming problem would have no optimal solution.

We now want a new tableau where u and the new entering variable y are the pivoting columns. We do this using elementary row operations just as we did in Gaussian Elimination (except, of course, we are not putting the matrix in reduced row-echelon form. We want the pivoting 1 at the intersection of the entering column and the departing row:

| | x | y | u | v | z | |
|---|---|---|---|---|---|---|
| u | 1 | 1 | 1 | 0 | 0 | 4 | |
| v | 1 | 3 | 0 | 1 | 0 | 6 | |
| | -2 | -3 | 0 | 0 | 1 | 0 | |

We put a 1 in place of the 3 via the operation 1/3 R2 and get

| | x | y | u | v | z | |
|---|---|---|---|---|---|---|
| | 1 | 1 | 1 | 0 | 0 | 4 | |
| y | 1/3 | 1 | 0 | 1/3 | 0 | 2 | |
| | -2 | -3 | 0 | 0 | 1 | 0 | |

We then put a zero above and below the pivoting 1 via the operations -R2 + R1 and 3R2 + R3 to get

| | x | y | u | v | z | |
|---|---|---|---|---|---|---|
| u | 2/3 | 0 | 1 | -1/3 | 0 | 2 | |
| y | 1/3 | 1 | 0 | 1/3 | 0 | 2 | |
| | -1 | 0 | 0 | 1 | 1 | 6 | |

At this point, reading off the information from the tableau as we did previously, \((x, y, u, v) = (0, 2, 0, 0)\) with \(z = 6\). Take note that any non pivot variables must be zero, just like in the initial tableau. Notice that \(y\) has taken the place of \(v\) in the left-most column as the new pivot variable (hence, the terminology entering and departing from pivoting status). Notice also that we are now at the extreme point \((0, 2)\) of the feasible region of the standard problem.

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_72_0.png)

We are not yet at the optimal solution, since there are still negative values in the objective row. We will now obtain the next tableau without any more fanfare. There is a \(-1\) in the \(x\) column, and being the only negative number \(x\) must be the next entering variable. The resulting ratios are then \(2/(2/3) = 3\) and \(2/(1/3) = 6\) with the first being the smaller, and so \(u\) is now the next departing variable. The \(2/3\) will become the next pivoting \(1\) via the operation \((3/2)R_1 \rightarrow R_1\) to get

| | x | y | u | v | z | |
|---|---|---|---|---|---|---|
| | 1 | 0 | 3/2 | -1/2 | 0 | 3 | |
| | 1/3 | 1 | 0 | 1/3 | 0 | 2 | |
| | -1 | 0 | 0 | 1 | 1 | 6 | |

We then put zeros below the pivoting 1 via the operations \(-(1/3)R_1 + R_2\) and \(R_1 + R_3\) to get

| | x | y | u | v | z | |
|---|---|---|---|---|---|---|
| x | 1 | 0 | 3/2 | -1/2 | 0 | 3 | |
| y | 0 | 1 | -1/2 | 1/2 | 0 | 1 | |
| | 0 | 0 | 3/2 | 1/2 | 1 | 9 | |

Reading off the information from the tableau, \((x, y, u, v) = (3, 1, 0, 0)\) with \(z = 9\). Notice that \(x\) has now taken the place of \(u\) in the left-most column as the new pivoting variable. Again, notice that we are now at the extreme point \((3,1)\) of the feasible region of the standard problem.

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_73_0.png)

We are now at the optimal solution, since the values in the objective row are all non-negative. Hence, the optimal solution to the linear programming problem is \(x = 3\) and \(y = 1\) with corresponding maximal value of \(z = 9\), just as we had found before using the geometric method of looking at the picture.

There is one last comment to make about the Simplex Method. Notice that the \(z\) column never changes throughout the whole process and in fact adds no additional information about the optimal solution. Hence, from now on we shall omit the \(z\) column. Let's solve another problem from start to finish by applying the algorithm that was just gone over carefully.

### Example 2.17

A toy manufacturer is producing two kinds of toys. The first toy will net a profit of $2, while the second toy nets him a profit of $3. Both toys weigh one pound. The first toy takes up a cubic foot of space while the second takes up two cubic feet. These toys have to be packed into crates to be delivered. The crate can carry no more than 12 pounds and can hold at most 20 cubic feet of toys. The first toy requires two workers to produce it, while the second requires only one. The company has 20 workers at its disposal, however each worker will only work on a single toy. How many toys of each type should be produced in order to maximize the company's profits?

If we let x represent the number of the first toy produced and y the number of the second produced, then our profit objective function becomes z = 2x + 3y. The information about the weight of the toys leads to the constraint x + y <= 12. The information about the space taken by the toys leads to the constraint x + 2y <= 20. The information about the number of workers needed to produce the toys leads to the constraint 2x + y <= 20. Therefore, our linear programming problem (already in standard form) is

Maximize z = 2x + 3y, Subject to \(\begin{cases} x + y \le 12 \\ x + 2y \le 20 \\ 2x + y \le 20 \\ x, y \ge 0 \end{cases}\)

In canonical form the problem becomes

Maximize z = 2x + 3y, Subject to \(\begin{cases} x + y + u = 12 \\ x + 2y + v = 20 \\ 2x + y + w = 20 \\ x, y, u, v, w \ge 0 \end{cases}\)

Therefore, the initial tableau (with the z column now omitted as per earlier comments) is

| | x | y | u | v | w | |
|---|---|---|---|---|---|---|
| u | 1 | 1 | 1 | 0 | 0 | 12 | |
| v | 1 | 2 | 0 | 1 | 0 | 20 | |
| w | 2 | 1 | 0 | 0 | 1 | 20 | |
| | -2 | -3 | 0 | 0 | 0 | 0 | |

Since -3 is the smallest negative number in the objective row, we select y as the entering variable and compute the three corresponding ratios:

| | x | y | u | v | w | | |
|---|---|---|---|---|---|---|---|
| u | 1 | 1 | 1 | 0 | 0 | 12 | <- 12/1 = 12 |
| v | 1 | 2 | 0 | 1 | 0 | 20 | <- 20/2 = 10 |
| w | 2 | 1 | 0 | 0 | 1 | 20 | <- 20/1 = 20 |
| | -2 | -3 | 0 | 0 | 0 | 0 | |

The smallest positive ratio is 10 and so we select v as the departing variable. So we must put a pivoting 1 in the second row, second column via the operation (1/2)R2:

| | x | y | u | v | w | |
|---|---|---|---|---|---|---|
| | 1 | 1 | 1 | 0 | 0 | 12 | |
| | 1/2 | 1 | 0 | 1/2 | 0 | 10 | |
| | 2 | 1 | 0 | 0 | 1 | 20 | |
| | -2 | -3 | 0 | 0 | 0 | 0 | |

Now we put zeros in the rest of the column via the operations -R2 + R1, -R2 + R3 and 3R2 + R4 to get

| | x | y | u | v | w | |
|---|---|---|---|---|---|---|
| u | 1/2 | 0 | 1 | -1/2 | 0 | 2 | |
| y | 1/2 | 1 | 0 | 1/2 | 0 | 10 | |
| w | 3/2 | 0 | 0 | -1/2 | 1 | 10 | |
| | -1/2 | 0 | 0 | 3/2 | 0 | 30 | |

Notice that the optimal criterion is not yet satisfied, since there is still a negative number in the objective row, so we must repeat the steps in the process. The entering variable corresponds to the smallest negative value (in this case the only negative value) in the objective row, namely -1/2, and so x is now the entering variable. Again, we compute the corresponding ratios:

