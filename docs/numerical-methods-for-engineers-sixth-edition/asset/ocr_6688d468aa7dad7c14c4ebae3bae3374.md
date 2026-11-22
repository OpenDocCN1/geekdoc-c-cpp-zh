# 15.1.3 The Simplex Method

The simplex method is predicated on the assumption that the optimal solution will be an extreme point. Thus, the approach must be able to discern whether during problem solution an extreme point occurs. To do this, the constraint equations are reformulated as equalities by introducing what are called slack variables.

Slack Variables. As the name implies, a slack variable measures how much of a constrained resource is available that is, how much “slack” of the resource is available. For example, recall the resource constraint used in Examples 15.1 and 15.2,

```
7x_1 + 11x_2 \le 77
```

We can define a slack variable $S_1$ as the amount of raw gas that is not used for a particular production level $(x_1, x_2)$. If this quantity is added to the left side of the constraint, it makes the relationship exact,

```
7x_1 + 11x_2 + S_1 = 77
```

Now recognize what the slack variable tells us. If it is positive, it means that we have some “slack” for this constraint. That is, we have some surplus resource that is not being fully utilized. If it is negative, it tells us that we have exceeded the constraint. Finally, if it is zero, we exactly meet the constraint. That is, we have used up all the allowable resource. Since this is exactly the condition where constraint lines intersect, the slack variable provides a means to detect extreme points.

A different slack variable is developed for each constraint equation, resulting in what is called the fully augmented version,

# Maximize $Z = 150x_1 + 175x_2$

subject to

| Equation | | Value | Label |
|---|---|---|---|
| $7x_1 + 11x_2 + S_1$ | = | 77 | (15.4a) |
| $10x_1 + 8x_2 + S_2$ | = | 80 | (15.4b) |
| $x_1 + S_3$ | = | 9 | (15.4c) |
| $x_2 + S_4$ | = | 6 | (15.4d) |
| $x_1, x_2, S_1, S_2, S_3, S_4 \ge 0$ | | | |

Notice how we have set up the four equality equations so that the unknowns are aligned in columns. We did this to underscore that we are now dealing with a system of linear algebraic equations (recall Part Three). In the following section, we will show how these equations can be used to determine extreme points algebraically.

Algebraic Solution. In contrast to Part Three, where we had $n$ equations with $n$ unknowns, our example system (Eqs. (15.4)) is underspecified or underdetermined, that is, it has more unknowns than equations. In general terms, there are $n$ structural variables (that is, the original unknowns), $m$ surplus or slack variables (one per constraint), and $n + m$ total variables (structural plus surplus). For the gas production problem we have 2 structural variables, 4 slack variables, and 6 total variables. Thus, the problem involves solving 4 equations with 6 unknowns.