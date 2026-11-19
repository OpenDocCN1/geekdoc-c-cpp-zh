![](bbox=[0.15, 0.1, 0.85, 0.29])

Figure 2.6 Diagram showing a decomposition of the sum of the first n positive integers S(n) that uses two subproblems of half the size as the original.

![](bbox=[0.13, 0.41, 0.87, 0.56])

indicating that S(n) can be obtained by multiplying the result of S(n/2) times 2, and adding (n/2)^2. Although the decomposition of the problem is unique (S(n/2), this example shows that we can use the result of the subproblem several times in order to arrive at the solution of the original problem. In this case, we can interpret that the recursive case uses S(n/2) twice.

This recursive case can also be obtained through the diagrams that depict S(n) as a triangular pyramid of blocks. In particular, Figure 2.6 illustrates the same reasoning that leads to S(n) = 2S(n/2) + (n/2)^2 through these representations. The nature of this particular diagram, where the solution to the problem consists of adding up blocks, facilitates obtaining recursive cases.

# 2.5.2 Concrete instances

In the previous example involving the sum of the first positive integers it is straightforward to express the result of the recursive method as a