constraints are all positive. Therefore, the method we will develop in this section will not work on the example we have been discussing thus far, because of the -100 or the -75 appearing in the problem when put in standard form.

**Definition 2.8** A feasible solution to a standard linear programming problem is a set of values for the unknowns which satisfy all the constraints. The collection of all such solutions is called the **feasible region**. If, in addition to being feasible, the set of values of the unknowns also maximizes the objective function, then we call this set of values an **optimal solution**.

Optimal solutions are what we are striving for in this section for these are the solutions to linear programming problems. In solving a linear programming problem there are three possible outcomes.

+   1. EMPTY: The feasible region is empty.
+   2. UNBOUNDED: The feasible region is non-empty and the objective function is unbounded on the feasible region.
+   3. FINITE: The feasible region is non-empty and the objective function is bounded on the feasible region.

In the first case there is certainly no optimal solution since such a solution can only be found among the feasible ones. In the second case there is also no optimal solution, since the objective function can be as large as we please on the feasible region and hence there is no maximal value. It is only the last case for which there exists an optimal solution.

Let's look at a particular example of a linear programming problem which we will eventually be able to solve in this section.

# # Example 2.14

```
Maximize z = 2x + 3y, Subject to \begin{cases} x + y \le 4 \\ x + 3y \le 6 \\ x, y \ge 0 \end{cases}
```

The feasible region can be represented geometrically by graphing the solution to each inequality, which will be a half-plane, and then finding out where these half-planes overlap. Such techniques are developed in any basic algebra course so we omit the details and simply represent the feasible region.