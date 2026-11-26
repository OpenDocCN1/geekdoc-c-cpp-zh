From a geometric viewpoint, the system of equations establishing the constraints, defines an m-dimensional convex polyhedron called the *convex set*. It can be proven that the system possible solutions, called *feasible solutions*, are all contained inside the polyhedron defined in this way. It can also be proven, if the objective function has a minimum and if the system solution is unique (*optimal solution*), it is a vertex of the convex set (called a *basis*). The proof of this property is beyond the scope of this textbook (for a complete treatment, see, for example, [Garvin (1960)]). However, it is easy to understand it when considering a two-dimensional problem, as shown in Section 18.3.2.

# 18.3.2 The simplex method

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

Therefore, we describe the general method applied to this simple case, in order to show graphically what occurs at each step. First of all, we need to transform the problem in the canonical form. To this purpose, we add a new auxiliary variable to the first and third equation, and subtract one to the second, to transform the system of inequalities to a system of equations. Moreover, we change the sign of the second equation, because its right hand