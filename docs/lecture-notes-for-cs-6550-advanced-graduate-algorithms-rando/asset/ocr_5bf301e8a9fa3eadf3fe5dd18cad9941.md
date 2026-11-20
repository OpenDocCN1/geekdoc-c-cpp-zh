# 7.5 Strengthening inequalities: the minimum knapsack problem

In this section, we turn to a minimization version of the knapsack problem introduced in Section 3.1. As in the previous version of the knapsack problem, we are given a set I of n items, I = {1, 2, ..., n}. Each item has a value v_i and a size s_i. In the previous version of the problem, we additionally had a knapsack capacity B, and the goal was to find the maximum-value subset of items such that the total size of the items was at most the capacity of the knapsack. In the minimization version of the problem, we are given a demand D, and the goal of the problem is to find a subset of items having minimum total size such that the total value is at least the demand. That is, we try to find a subset X \subseteq I of items minimizing s(X) = \sum_{i \in X} s_i subject to the constraint that v(X) = \sum_{i \in X} v_i \ge D.

We can formulate the problem as the following integer program, in which the primal variable x_i indicates whether item i is chosen to be in the solution or not:

```
minimize \sum_{i \in I} s_i x_i
subject to \sum_{i \in I} v_i x_i \ge D,
x_i \in \{0, 1\}, \forall i \in I.
```

We obtain a linear programming relaxation for the problem by replacing the constraints x_i \in \{0, 1\} with linear constraints 0 \le x_i \le 1 for all i \in I. However, this linear programming relaxation is not a particularly good one, in the sense that it has a bad integrality gap. Consider a two-item set I = {1, 2}, where v_1 = D - 1, v_2 = D, s_1 = 0 and s_2 = 1. The only feasible integer solutions require us to take item 2 (x_2 = 1), for a total size of 1. But the solution x_1 = 1, x_2 = 1/D is feasible for the linear programming relaxation and has total size 1/D. This example shows that the integrality gap of this formulation is at least 1/(1/D) = D.

To get a primal-dual algorithm with a reasonable performance guarantee, we must use a different integer programming formulation of the same problem, one with a better integrality gap. We introduce a new set of constraints, one for every subset A \subseteq I of items such that v(A) < D. Let D_A = D - v(A); we can think of D_A as the demand left over if the items in A are added to the knapsack. Notice that even if we select every item in the set A, we must still choose additional items of total value at least D_A. Given the set A, this is simply another minimum knapsack problem on the set of items I - A, where the desired demand is now D_A. Given A, we can also reduce the value of each item in I - A to be the minimum of its value and D_A; since the desired demand is D_A, we don't need the value of the item to be any larger. We let v_i^A = min(v_i, D_A). Then for any A \subseteq I and any set of items X \subseteq I such that v(X) \ge D, it is the case that \sum_{i \in X - A} v_i^A \ge D_A. We can then give the following integer programming formulation of the problem:

```
minimize \sum_{i \in I} s_i x_i
subject to \sum_{i \in I - A} v_i^A x_i \ge D_A, \forall A \subseteq I,
x_i \in \{0, 1\}, \forall i \in I.
```

As we argued above, any integer solution corresponding to a knapsack of value at least D is