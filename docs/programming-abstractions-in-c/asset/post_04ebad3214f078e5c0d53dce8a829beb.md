
for various values of N, you get a table that looks like this:

| N | (N² + N) / 2 |
|---|---|
| 10 | 55 |
| 50 | 1275 |
| 100 | 5050 |
| 500 | 125,250 |
| 1000 | 500,500 |
| 5000 | 12,502,500 |
| 10,000 | 50,005,000 |
| 50,000 | 1,250,025,000 |
| 100,000 | 5,000,050,000 |

Because the running time of the selection sort algorithm is presumably related to the amount of work the algorithm needs to do, the values in this table should be roughly proportional to the observed execution time of the algorithm, which turns out to be true. If you look at the measured timing data for selection sort in Figure 10-2, for example, you discover that the algorithm requires 1.58 seconds to sort 10,000 numbers. In that time, the selection sort algorithm has to perform 50,005,000 operations in its innermost loop. Assuming that there is indeed a proportionality relationship between these two values, dividing the time by the number of operations gives the following estimate of the proportionality constant:

1.58 seconds / 50,005,000 = 3.16 × 10⁻⁸ seconds

If you apply this same proportionality constant to the other entries in the table, you discover that the formula

# FIGURE 10-2 Observed and estimated times for selection sort

| N | Observed time | Estimated time | Error |
|---|---|---|---|
| 10 | 0.00000024 sec | 0.00000017 sec | 28% |
| 50 | 0.0000448 sec | 0.0000403 sec | 10% |
| 100 | 0.000169 sec | 0.000159 sec | 6% |
| 500 | 0.00402 sec | 0.00395 sec | 2% |
| 1000 | 0.0159 sec | 0.0159 sec | < 1% |
| 5000 | 0.395 sec | 0.395 sec | < 1% |
| 10,000 | 1.58 sec | 1.58 sec | < 1% |
| 50,000 | 39.6 sec | 39.5 sec | < 1% |
| 100,000 | 158.7 sec | 158.0 sec | < 1% |

3.16 × 10⁻⁸ seconds × (N² + N) / 2

offers a reasonable approximation of the running time, at least for large values of N. The observed times and the estimates calculated using this formula appear in Figure 10-2, along with the relative error between the two.

## 10.2 Computational complexity

The problem with carrying out a detailed analysis like the one shown in Figure 10-2 is that you end up with too much information. Although it is occasionally useful to have a formula for predicting exactly how long a program will take, you can usually get away with more qualitative measures. The reason that selection sort is impractical for large values of N has little to do with the precise timing characteristics of a particular implementation running on the laptop I happen to own at the moment. The problem is simpler and more fundamental. At its essence, the problem with selection sort is that doubling the size of the input vector increases the running time of the selection sort algorithm by a factor of four, which means that the running time grows more quickly than the number of elements in the vector.

The most valuable qualitative insights you can obtain about algorithmic efficiency are usually those that help you understand how the performance of an algorithm responds to changes in problem size. Problem size is usually easy to quantify. For algorithms that operate on numbers, it generally makes sense to let the numbers themselves represent the problem size. For most algorithms that operate on arrays or vectors, you can use the number of elements. When evaluating algorithmic efficiency, computer scientists traditionally use the letter N to indicate the size of the problem, no matter how it is calculated. The relationship between N and the performance of an algorithm as N becomes large is called the computational complexity of that algorithm. In general, the most important measure of performance is execution time, although it is also possible to apply complexity analysis to other concerns, such as the amount of memory space required. Unless otherwise stated, all assessments of complexity used in this text refer to execution time.

### Big-O notation

Computer scientists use a special shorthand called big-O notation to denote the computational complexity of algorithms. Big-O notation was introduced by the German mathematician Paul Bachmann in 1892—long before the development of computers. The notation itself is very simple and consists of the letter O, followed by a formula enclosed in parentheses. When it is used to specify computational complexity, the formula is usually a simple function involving the problem size N. For example, in this chapter you will soon encounter the big-O expression

$O(N^2)$

which is read aloud as “big-oh of N squared.”

Big-O notation is used to specify qualitative approximations and is therefore ideal for expressing the computational complexity of an algorithm. Coming as it does from mathematics, big-O notation has a precise definition, which appears later in this chapter in the section entitled “A formal definition of big-O.” At this point, however, it is far more important for you—no matter whether you think of yourself as a programmer or a computer scientist—to understand what big-O means from a more intuitive point of view.

### Standard simplifications of big-O

When you use big-O notation to estimate the computational complexity of an algorithm, the goal is to provide a qualitative insight as to how changes in N affect the algorithmic performance as N becomes large. Because big-O notation is not intended to be a quantitative measure, it is not only appropriate but desirable to reduce the formula inside the parentheses so that it captures the qualitative behavior of the algorithm in the simplest possible form. The most common simplifications that you can make when using big-O notation are as follows:

- Eliminate any term whose contribution to the total ceases to be significant as N becomes large. When a formula involves several terms added together, one of those terms often grows much faster than the others and ends up dominating the entire expression as N becomes large. For large values of N, this term alone will control the running time of the algorithm, and you can ignore the other terms in the formula entirely.

- Eliminate any constant factors. When you calculate computational complexity, your main concern is how running time changes as a function of the problem size N. Constant factors have no effect on the overall pattern. If you bought a machine that was twice as fast as your old one, any algorithm that you executed on your machine would run twice as fast as before for every value of N. The growth pattern, however, would remain exactly the same. Thus, you can ignore constant factors when you use big-O notation.

### The computational complexity of selection sort

You can apply the simplification rules from the preceding section to derive a big-O expression for the computational complexity of selection sort. From the analysis in the section “Analyzing the performance of selection sort” earlier in the chapter, you know that the running time of the selection sort algorithm for a vector of N elements is proportional to

\(\frac{N^2 + N}{2}\)

![](img/0b1a45d6f24e03accf8c3b950de16661_450_0.png)

Although it would be mathematically correct to use this formula directly in the big-O expression

\(O(\frac{N^2 + N}{2})\)

you would never do so in practice because the formula inside the parentheses is not expressed in the simplest form.

The first step toward simplifying this relationship is to recognize that the formula is actually the sum of two terms, as follows:

\(\frac{N^2}{2} + \frac{N}{2}\)

You then need to consider the contribution of each of these terms to the total formula as N increases in size, which is illustrated by the following table:

| N | N²/2 | N/2 | (N² + N)/2 |
|---|---|---|---|
| 10 | 50 | 5 | 55 |
| 100 | 5000 | 50 | 5050 |
| 1000 | 500,000 | 500 | 500,500 |
| 10,000 | 50,000,000 | 5000 | 50,005,000 |
| 100,000 | 5,000,000,000 | 50,000 | 5,000,050,000 |

As N increases, the term involving N² quickly dominates the term involving N. As a result, the simplification rule allows you to eliminate the smaller term from the expression. Even so, you would not write that the computational complexity of selection sort is

\(O(\frac{N^2}{2})\)

![](img/0b1a45d6f24e03accf8c3b950de16661_450_1.png)

because you can eliminate the constant factor. The simplest expression you can use to indicate the complexity of selection sort is

\(O(N^2)\)

This expression captures the essence of the performance of selection sort. As the size of the problem increases, the running time tends to grow by the square of that increase. Thus, if you double the size of the vector, the running time goes up by a
