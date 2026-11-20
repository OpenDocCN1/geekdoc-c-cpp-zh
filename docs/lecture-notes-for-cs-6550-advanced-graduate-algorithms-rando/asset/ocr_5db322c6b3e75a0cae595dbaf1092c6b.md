we see that

```
\sum_{j \in I} w_j \le \sum_{j=1}^m w_j \cdot (f \cdot x_j^*)\n= f \sum_{j=1}^m w_j x_j^*\n= f \cdot Z_{LP}^*\n\le f \cdot \text{OPT},
```

where the final inequality follows from the argument above that $Z_{LP}^* \le \text{OPT}$.

In the special case of the vertex cover problem, $f_i = 2$ for each vertex $i \in V$, since each edge is incident to exactly two vertices. Thus, the rounding algorithm gives a 2-approximation algorithm for the vertex cover problem.

This particular algorithm allows us to have an $\alpha$ *fortiori* guarantee for each input. While we know that for any input, the solution produced has cost at most a factor of $f$ more than the cost of an optimal solution, we can for any input compare the value of the solution we find with the value of the linear programming relaxation. If the algorithm finds a set cover $I$, let $\alpha = \sum_{j \in I} w_j / Z_{LP}^*$. From the proof above, we know that $\alpha \le f$. However, for any given input, it could be the case that $\alpha$ is significantly smaller than $f$; in this case we know that $\sum_{j \in I} w_j = \alpha Z_{LP}^* \le \alpha \text{OPT}$, and the solution is within a factor of $\alpha$ of optimal. The algorithm can easily round $\alpha$, given a dual solution $\alpha$, given that it computes $I$ and solves the LP relaxation.

# 1.4 Rounding a dual solution

Often it will be useful to consider the dual of the linear programming relaxation of a given problem. Again, we will give a very brief introduction to the concept of the dual of a linear program in the context of the set cover problem, and more in-depth introductions to the topic will be cited in the notes at the end of this chapter.

To begin, we suppose that each element $e_i$ is charged some nonnegative price $y_i \ge 0$ for its coverage by a set cover. Intuitively, it might be the case that some elements can be covered with low-weight subsets, while other elements might require high-weight subsets to cover them; we would like to be able to capture this distinction by charging low prices to the former and high prices to the latter. In order for the prices to be reasonable, it cannot be the case that the sum of the prices of elements in a subset $S_j$ is more than the weight of the set, since we are able to cover all of those elements by paying weight $w_j$. Thus, for each subset $S_j$ we have the following limit on the prices:

```
\sum_{i: e_i \in S_j} y_i \le w_j.
```

We can find the highest total price that the elements can be charged by the following linear program:

```
maximize \sum_{i=1}^n y_i\nsubject to \sum_{i: e_i \in S_j} y_i \le w_j, \quad j=1, \dots, m,\n\quad y_i \ge 0, \quad i=1, \dots, n.
```