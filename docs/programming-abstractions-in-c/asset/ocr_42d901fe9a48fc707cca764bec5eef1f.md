$O(N^2)$

which is read aloud as “big-oh of N squared.”

Big-O notation is used to specify qualitative approximations and is therefore ideal for expressing the computational complexity of an algorithm. Coming as it does from mathematics, big-O notation has a precise definition, which appears later in this chapter in the section entitled “A formal definition of big-O.” At this point, however, it is far more important for you—no matter whether you think of yourself as a programmer or a computer scientist—to understand what big-O means from a more intuitive point of view.

# Standard simplifications of big-O

When you use big-O notation to estimate the computational complexity of an algorithm, the goal is to provide a qualitative insight as to how changes in N affect the algorithmic performance as N becomes large. Because big-O notation is not intended to be a quantitative measure, it is not only appropriate but desirable to reduce the formula inside the parentheses so that it captures the qualitative behavior of the algorithm in the simplest possible form. The most common simplifications that you can make when using big-O notation are as follows:

+   1. Eliminate any term whose contribution to the total ceases to be significant as N becomes large. When a formula involves several terms added together, one of those terms often grows much faster than the others and ends up dominating the entire expression as N becomes large. For large values of N, this term alone will control the running time of the algorithm, and you can ignore the other terms in the formula entirely.

+   2. Eliminate any constant factors. When you calculate computational complexity, your main concern is how running time changes as a function of the problem size N. Constant factors have no effect on the overall pattern. If you bought a machine that was twice as fast as your old one, any algorithm that you executed on your machine would run twice as fast as before for every value of N. The growth pattern, however, would remain exactly the same. Thus, you can ignore constant factors when you use big-O notation.

# The computational complexity of selection sort

You can apply the simplification rules from the preceding section to derive a big-O expression for the computational complexity of selection sort. From the analysis in the section “Analyzing the performance of selection sort” earlier in the chapter, you know that the running time of the selection sort algorithm for a vector of N elements is proportional to