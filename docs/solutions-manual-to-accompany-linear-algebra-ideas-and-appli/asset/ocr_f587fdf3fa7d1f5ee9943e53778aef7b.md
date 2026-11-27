Proof. Assume that $M$ is $n \times n$ and let $B = M^2$. Then

$b_{ij} = m_{i1}m_{1j} + m_{i2}m_{2j} + \dots + m_{in}m_{nj}$

The entry $m_{ij}m_{jy}$ is nonzero if and only if there is both an arrow from $V_i$ to $V_j$ and an arrow from $V_j$ to $V_y$—that is, there is a 2-step connection between $V_i$ and $V_y$ through $V_j$.

In this case, $m_{ij}m_{jy} = 1$. Hence, summing over $j$ yields the total number of 2-step connections between $V_i$ and $V_j$. This proves our theorem for k = 2.

More generally, suppose we have shown our theorem for all m < k, where k is some integer. Let $B = M^k = MC$ where $C = M^{k-1}$. Then

$b_{ij} = m_{i1}c_{1j} + m_{i2}c_{2j} + \dots + m_{in}c_{nj}$

Note that C is the matrix of ((k - 1)-step connections of our graph. Hence, $m_{ij}c_{ij}$ is nonzero if and only if there is both an arrow from $V_i$ to $V_j$ and a (k - 1)-step connection from $V_j$ to $V_y$—that is, there is a k-step connection between $V_i$ and $V_j$ that begins by connecting $V_j$ with $V_j$. As before, $m_{ij}c_{ij}$ is the number of such connections and summing over j yields the total number of k-step connections between $V_i$ and $V_j$, proving the theorem.

# Self-Study Questions

+   3.1 ✓ A certain airline has two round-trip flights daily between Indianapolis and Chicago. How many 2-step connections are there between Indianapolis and itself, allowing overnight stays?

+   3.2 The same airline has a daily round-trip flight between Chicago and Denver. How many 2-step connections are there between Indianapolis and Denver, allowing overnight stays?

+   3.3 ✓ What is the 2-step connection matrix for the graph described by the following matrix?

| 0 | 2 | 1 |
|---|---|---|
| 1 | 0 | 2 |
| 3 | 1 | 0 |

# EXERCISES

+   3.60 Compute the matrix for the route maps in Figure 1.9 on page 27. Use these matrices to find the 2-step connectivity matrices. Finally, use these matrices to draw the 2-step connectivity graphs. (Note: To indicate many arrows between two vertices, draw one arrow and write next to it the number of arrows it represents. You can download a copy of this figure and the others in this section from the companion website for the text.)