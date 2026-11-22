
Simplex Method Implementation. The simplex method avoids inefficiencies outlined in the previous section. It does this by starting with a basic feasible solution. Then it moves through a sequence of other basic feasible solutions that successively improve the value of the objective function. Eventually, the optimal value is reached and the method is terminated.

We will illustrate the approach using the gas-processing problem from Examples 15.1 and 15.2. The first step is to start at a basic feasible solution (that is, at an extreme corner point of the feasible space). For cases like ours, an obvious starting point would be point A; that is, x1 = x2 = 0. The original 6 equations with 4 unknowns become

S1 = 77
S2 = 80
S3 = 9
S4 = 6

Thus, the starting values for the basic variables are given automatically as being equal to the right-hand sides of the constraints.

Before proceeding to the next step, the beginning information can now be summarized in a convenient tabular format called a tableau. As shown below, the tableau provides a concise summary of the key information constituting the linear programming problem.

| Basic | Z | x1 | x2 | S1 | S2 | S3 | S4 | Solution | Intercept |
|---|---|---|---|---|---|---|---|---|---|
| Z | 1 | -150 | -175 | 0 | 0 | 0 | 0 | 0 | |
| S1 | 0 | 7 | -1 | 1 | 0 | 0 | 0 | 77 | 11 |
| S2 | 0 | 10 | 8 | 0 | 1 | 0 | 0 | 80 | 8 |
| S3 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 9 | 9 |
| S4 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 6 | ∞ |

Notice that for the purposes of the tableau, the objective function is expressed as

Z - 150x1 - 175x2 - 0S1 - 0S2 - 0S3 - 0S4 = 0 (15.5)

The next step involves moving to a new basic feasible solution that leads to an improvement of the objective function. This is accomplished by increasing a current non-basic variable (at this point, x1 or x2) above zero so that Z increases. Recall that, for the present example, extreme points must have 2 zero values. Therefore, one of the current basic variables (S1, S2, S3, or S4) must also be set to zero.

To summarize this important step: one of the current nonbasic variables must be made basic (nonzero). This variable is called the entering variable. In the process, one of the current basic variables is made nonbasic (zero). This variable is called the leaving variable.

Now, let us develop a mathematical approach for choosing the entering and leaving variables. Because of the convention by which the objective function is written [Eq. (15.5)], the entering variable can be any variable in the objective function having a negative coefficient (because this will make Z bigger). The variable with the largest negative value is conventionally chosen because it usually leads to the largest increase in Z. For our case,

![](img/fc7b42e05f5134f23c6670046af93d32_417_0.png)

FIGURE 15.3 Graphical depiction of how the simplex method successively moves through feasible basic solutions to arrive at the optimum in an efficient manner.

$x_2$ would be the entering variable since its coefficient, $-175$, is more negative than the coefficient of $x_1$, $-150$.

At this point the graphical solution can be consulted for insight. As in Fig. 15.3, we start at the initial point A. Based on its coefficient, $x_2$ should be chosen to enter. However, to keep the present example brief, we choose $x_1$ since we can see from the graph that this will bring us to the maximum quicker.

Next, we must choose the leaving variable from among the current basic variables—$S_1, S_2, S_3$, or $S_4$. Graphically, we can see that there are two possibilities. Moving to point $B$ will drive $S_2$ to zero, whereas moving to point $F$ will drive $S_1$ to zero. However, the graph also makes it clear that $F$ is not possible because it lies outside the feasible solution space. Thus, we decide to move from $A$ to $B$.

How is the same result detected mathematically? One way is to calculate the values at which the constraint lines intersect the axis or line corresponding to the entering variable (in our case, the $x_1$ axis). We can calculate this value as the ratio of the right-hand side of the constraint (the “Solution” column of the tableau) to the corresponding coefficient of $x_1$. For example, for the first constraints slack variable $S_1$, the result is

Intercept = \(\frac{77}{7} = 11\)

The remaining intercepts can be calculated and listed as the last column of the tableau. Because 8 is the smallest positive intercept, it means that the second constraint line will be reached first as $x_1$ is increased. Hence, $S_2$ should be the leaving variable.

At this point, we have moved to point B (x2 = S2 = 0), and the new basic solution becomes

7x1 + S1   = 77
10x1       = 80
x1   + S3  = 9
S4         = 6

The solution of this system of equations effectively defines the values of the basic variables at point B: x1 = 8, S1 = 21, S3 = 1, and S4 = 6.

The tableau can be used to make the same calculation by employing the Gauss-Jordan method. Recall that the basic strategy behind Gauss-Jordan involved converting the pivot element to 1 and then eliminating the coefficients in the same column above and below the pivot element (recall Sec. 9.7).

For this example, the pivot row is S2 (the leaving variable) and the pivot element is 10 (the coefficient of the entering variable, x1). Dividing the row by 10 and replacing S2 by x1 gives

| Basic | Z | x1 | x2 | S1 | S2 | S3 | S4 | Solution | Intercept |
|---|---|---|---|---|---|---|---|---|---|
| Z | 1 | -150 | -175 | 0 | 0 | 0 | 0 | 0 | |
| S1 | 0 | -7 | 11 | 1 | 0 | 0 | 0 | 77 | |
| x1 | 0 | 1 | 0.8 | 0 | 0.1 | 0 | 0 | 8 | |
| S3 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 9 | |
| S4 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 6 | |

Next, the x1 coefficients in the other rows can be eliminated. For example, for the objective function row, the pivot row is multiplied by -150 and the result subtracted from the first row to give

| Z | x1 | x2 | S1 | S2 | S3 | S4 | Solution |
|---|---|---|---|---|---|---|---|
| 1 | -150 | -175 | 0 | 0 | 0 | 0 | 0 |
| -0 | -(-150) | -(-120) | -0 | -(-15) | 0 | 0 | -(-1200) |
| 1 | 0 | -55 | 0 | 15 | 0 | 0 | 1200 |

Similar operations can be performed on the remaining rows to give the new tableau,

| Basic | Z | x1 | x2 | S1 | S2 | S3 | S4 | Solution | Intercept |
|---|---|---|---|---|---|---|---|---|---|
| Z | 1 | 0 | -55 | 0 | 1.5 | 0 | 0 | 1200 | |
| S1 | 0 | 0 | -5.4 | 1 | -0.7 | 0 | 0 | 21 | 3.889 |
| x1 | 0 | 1 | 0.8 | 0 | 0.1 | 0 | 0 | 8 | 10 |
| S3 | 0 | 0 | -0.8 | 0 | -0.1 | 1 | 0 | 1 | -1.25 |
| S4 | 0 | 0 | -0.8 | 0 | -0.1 | 0 | 1 | 6 | -12.5 |
| S2 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 6 | 6 |

Thus, the new tableau summarizes all the information for point B. This includes the fact that this move has increased the objective function to Z = 1200.

This tableau can then be used to chart our next, and in this case final, step. Only one more variable, x2, has a negative value in the objective function, and it is therefore chosen as the entering variable. According to the intercept values (now calculated as the solution column over the coefficients in the x2 column), the first constraint has the smallest positive value, and therefore, S1 is selected as the leaving variable. Thus, the simplex method moves us from points B to C in Fig. 15.3. Finally, the Gauss-Jordan elimination can be implemented to solve the simultaneous equations. The result is the final tableau,

| Basic | Z | x1 | x2 | S1 | S2 | S3 | S4 | Solution |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Z | 1 | 0 | 0 | 10.1852 | 7.8704 | 0 | 0 | 1413.889 |
| x2 | 0 | 0 | 1 | 0.1852 | -0.1296 | 0 | 0 | 3.889 |
| x1 | 0 | 1 | 0 | -0.1481 | 0.2037 | 0 | 0 | 4.889 |
| S3 | 0 | 0 | 0 | 0.1481 | -0.2037 | 1 | 0 | 4.111 |
| S4 | 0 | 0 | 0 | -0.1852 | 0.1296 | 0 | 1 | 2.111 |

We know that the result is final because there are no negative coefficients remaining in the objective function row. The final solution is tabulated as x1 = 3.889 and x2 = 4.889, which give a maximum objective function of Z = 1413.889. Further, because S2 and S1 are still in the basis, we know that the solution is limited by the first and second constraints.

## 15.2 NONLINEAR CONSTRAINED OPTIMIZATION

There are a number of approaches for handling nonlinear optimization problems in the presence of constraints. These can generally be divided into indirect and direct approaches (Rao, 1996). A typical indirect approach uses so-called penalty functions. These involve placing additional expressions to make the objective function less optimal as the solution approaches a constraint. Thus, the solution will be discouraged from violating constraints. Although such methods can be useful in some problems, they can become arduous when the problem involves many constraints.

The generalized reduced gradient (GRG) search method is one of the more popular of the direct methods (for details, see Fylstra et al., 1998; Lasdon et al., 1978; Lasdon and Smith, 1992). It is, in fact, the nonlinear method used within the Excel Solver.

It first "reduces" the problem to an unconstrained optimization problem. It does this by solving a set of nonlinear equations for the basic variables in terms of the nonbasic variables. Then, the unconstrained problem is solved using approaches similar to those described in Chap. 14. First, a search direction is chosen along which an improvement in the objective function is sought. The default choice is a quasi-Newton approach (BFGS) that, as described in Chap. 14, requires storage of an approximation of the Hessian matrix. This approach performs well for most cases. The conjugate gradient approach is also available in Excel as an alternative for large problems. The Excel Solver has the nice feature that it automatically switches to the conjugate gradient method, depending on available storage. Once the search direction is established, a one-dimensional search is carried out along that direction using a variable step-size approach.
