
From a geometric viewpoint, the system of equations establishing the constraints, defines an m-dimensional convex polyhedron called the *convex set*. It can be proven that the system possible solutions, called *feasible solutions*, are all contained inside the polyhedron defined in this way. It can also be proven, if the objective function has a minimum and if the system solution is unique (*optimal solution*), it is a vertex of the convex set (called a *basis*). The proof of this property is beyond the scope of this textbook (for a complete treatment, see, for example, [Garvin (1960)]). However, it is easy to understand it when considering a two-dimensional problem, as shown in Section 18.3.2.

## 18.3.2 The simplex method

A linear programming problem can be solved with the *simplex method* applied in this section to a specific example. Suppose we want to find the maximum of the function

$$z = x_1 + 2x_2$$

in presence of the following constraints:

$$
\begin{cases}
-x_1 + 3x_2 \le +10 \\
-x_1 + x_2 \ge -6 \\
x_1 < +10
\end{cases}
$$

where $x_1$ and $x_2$ are nonnegative quantities. From a geometric point of view this is equivalent to searching a solution inside a convex polygon OABCD in the Cartesian plane in Figure 18.5, in which also some curves for which we have $z = C$, with $C$ constant are shown. From the figure it is clear that the maximum value of $z$ is reached when the line $z = C$ passes through the point B, which is one of the polygon vertices. The point B has coordinates (10, 20/3). In this case, the solution to the problem can be easily found graphically. However, when there are more than two variables this becomes difficult.

Therefore, we describe the general method applied to this simple case, in order to show graphically what occurs at each step. First of all, we need to transform the problem in the canonical form. To this purpose, we add a new auxiliary variable to the first and third equation, and subtract one to the second, to transform the system of inequalities to a system of equations. Moreover, we change the sign of the second equation, because its right hand side is negative:

![](img/570d1241c963f2cc16893c13be889b10_588_0.png)

Fig. 18.5 Geometric representation of a linear programming problem. We want to find the minimum of the function $z = x_1 + 2x_2$ inside the polygon OABCD. The dashed lines have constant $z$.

$$
\begin{cases}
-x_1 + 3x_2 + x_3 = 10 \\
x_1 - x_2 + x_4 = 6 \\
x_1 + x_5 = 10
\end{cases}
$$

Finally, as we are searching for the maximum, and not the minimum, value of $z$, we change the sign of the objective function by defining $z' = -x_1 - 2x_2$. We show the coefficients of the equations in a table, writing the coefficients $c_1$ and $c_2$ of the objective function variables (called *cost coefficients*) on the last row:

| -1 | 3 | 1 | 0 | 0 | 10 |
|---|---|---|---|---|---|
| 1 | -1 | 0 | 1 | 0 | 6 |
| 1 | 0 | 0 | 0 | 1 | 10 |
| -1 | -2 | 0 | 0 | 0 | 0 |

The table lower right element is reserved for the value of the function to be optimized. We now have a system of 3 equations and 5 unknowns, which is not determined and admits of several solutions. A trivial solution is found by searching the columns containing just one coefficient which is different from zero, i.e., the columns 3, 4 and 5. The corresponding variables form a so-called *basis*. In these cases, the solution is obvious: $x_j = b_i/a_{ij}$ (in this specific case, all $a_{ij} = 1$) for the basic variables, while $x_j = 0$ for the other ones. What we found is a basic feasible solution, but not an optimal one.

Geometrically, the solution coincides with the point O of Figure 18.5, and is (0, 0, 10, 6, 10). We note that, in order for z to grow (i.e., z' to decrease), we need to assign a positive value to $x_1$ or $x_2$. If we choose to assign $x_s$ a value different from zero, z increases for $c_s x_s$, but at least one of the variables $x_3$, $x_4$ and $x_5$ should vary in order for the system to be fully satisfied. To allow z to vary with as much as possible, it is convenient to change the value of the variable with the most negative cost coefficient, i.e., $x_2$. What is the maximum value of $x_2$? Obviously it is the one which, substituted in one of the equations, makes another basic variable to be equal to zero. If $x_s \neq 0$, and recalling that by definition $x_i \ge 0$, the equations become

\(x_i = b_i - a_{is}x_s \ge 0 \Leftrightarrow x_s \le \frac{b_i}{a_{is}} \text{ where } a_{is} > 0. \quad (18.7)\)

As this relation should be valid for each i, the highest value we can assign to $x_s$ is the minimum of the ratios $b_i/a_{is}$. If we indicate by r the equation corresponding to this value, we have that

\(x_s = \frac{b_r}{a_{rs}}. \quad (18.8)\)

In the case under study, s = 2 and r = 1. We can now try to rewrite the system such that $x_s = x_2$ only appears in the first equation (as r = 1). To this purpose, we just need to multiply the first equation by the coefficient of $x_s$ of each successive equation, divide it by $a_{rs}$ and subtract the two equations by means of the substitution:

\(a_{ij} \rightarrow a_{ij} - a_{is} \frac{a_{rj}}{a_{rs}}. \quad (18.9)\)

By performing this transformation, the system, still expressed as a table, becomes

| -1 | 3 | 1 | 0 | 0 | 10 |
|---|---|---|---|---|---|
| 2/3 | 0 | 1/3 | 1 | 0 | 28/3 |
| 1 | 0 | 0 | 0 | 1 | 10 |
| -3 | 0 | 5 | 0 | 0 | 20/3 |

It is easy to see that from this table we can identify a new basis, namely (0, 10/3, 0, 28/3, 10), which geometrically corresponds to the point A of Figure 18.5. Correspondingly, the objective function increases by $c_s x_s = 20/3$. Iterating further, we can increment the value of z, if we include $x_1$ in the basis. Applying the rule stating that the maximum value of $x_1$ is determined by finding the minimum (positive) value of the ratio between \(b_i\) and \(a_{is}\), it is immediately clear that in this case, we have \(r = 3\) (\(s\) naturally equals 1). Transforming the system according to the prescription given in (18.9), the table becomes

| 0 | 3 | 1 | 0 | 1 | 20 |
|---|---|---|---|---|---|
| 0 | 0 | 1/3 | 1 | -2/3 | 8/3 |
| 1 | 0 | 0 | 0 | 1 | 10 |
| 0 | 0 | 2/3 | 0 | 5/3 | 20/3 |

The basis is now (10, 20/3, 0, 8/3, 0) and coincides with the point B of Figure 18.5. Geometrically, we see we have reached the optimal solution. From an algebraic point of view, this is clear from the fact that there are no longer negative cost coefficients, meaning that we can no longer increase the objective function value.

Eventually, the objective function maximum is found, running along the surface of the convex set defined by the constraints, and moving from one vertex to another. To find the road, we just eliminate, at each step, an auxiliary variable from the feasible solution, thus maximizing the variables multiplied by their negative cost coefficient. Indicating the index of this variable by \(s\), this value is found by determining the equation of index \(r\) for which the ratio \(b_r/a_{rs}\) has the smallest positive value. Displaying the coefficients of the system of the constraint equations together with the equation defining the objective function in tabular form according to the schema given above, and transforming the table elements following the prescription (18.9), a new basis is determined. The variables of the new basis are found by identifying the columns containing only one coefficient which is different from zero. The procedure is iterated as long as all cost coefficients are zero or positive.

The table where all coefficients are displayed is called the *tableau*. To be precise, the term tableau is reserved to a slightly different table, used in the past when calculations were carried out by hand or with the help of a pocket calculator. Here we prefer to use the table in the form we defined, as it is more naturally represented on a computer.

To create a C program able to perform this type of optimization, we need first of all to define an array hosting the coefficients of the tableau and one to store the basis. The most general way to do this, is to define the pointers

```
double **tableau;
double *basis;
```
