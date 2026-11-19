![](bbox=[0.15, 0.1, 0.85, 0.38])

Figure 2.8 General diagram for thinking about recursive cases, when a problem is decomposed into several (N) self-similar subproblems.

![](bbox=[0.25, 0.45, 0.75, 0.53])

Figure 2.9 Alternative diagram showing a divide and conquer decomposition, and the recursive thought process, for the problem of finding the largest value in a list. The thick and thin arrows point to the solutions of the problem and subproblems, respectively.

| Inputs | Results |
| :--- | :--- |
| [5, -1, 3, 2, 4, 7, 2] | 7 |
| [5, -1, 3] | 5 |
| [2, 4, 7, 2] | 7 |

Figure 2.9 shows an alternative diagram that indicates the decomposition and recursive thought process for the problem. Both cases illustrate that each recursive call to one of the halves returns the greatest value in