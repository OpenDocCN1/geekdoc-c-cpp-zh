$(a_1b_2 + a_2)v_2 + \cdots + (a_1b_n + a_n)v_n \in \text{span}(v_2, \dots, v_n).$

Lemma 3.5 says that we may drop a linearly dependent vector from a list of vectors without reducing the size of the span. Another way to express this is that linearly dependent vectors make no real contribution to the size of the span. By repeating this process, assuming there is at least one non-zero vector, we can reduce the set of vectors to a linearly independent set of vectors which has the same span as the original set of vectors. We call this reduced set of linearly independent vectors the **necessary generators** (later we will see that they form what we will call a **basis** for the span).

The procedure which follows illustrates an algorithm for giving a nice description of the span of a collection of vectors in $\mathbb{R}^n$. $P$ or $M_{mn}$. The idea is that first we insert the vectors into the rows of a matrix (just as we had inserted them as columns to check linear independence), then we put this matrix in reduced row-echelon form. The process of row reducing will eliminate any linearly dependent vectors and the resulting non-zero rows will be the necessary generators of the span of the original vectors. See Section 3.6, Corollary 3.3 for a more formal explanation for why this process works.

**Example 3.34** We describe the span of $[1, 0, 1], [1, 1, 0], [3, 1, 2] \in \mathbb{R}^3$. First we form the matrix

\begin{bmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 3 & 1 & 2 \end{bmatrix} \text{ which reduces to } \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & -1 \\ 0 & 0 & 0 \end{bmatrix} .

Hence, the necessary generators are $[1, 0, 1], [0, 1, -1]$ and

span([1, 0, 1], [1, 1, 0], [3, 1, 2]) = span([1, 0, 1], [0, 1, -1])

= \{a[1, 0, 1] + b[0, 1, -1] \mid a, b \in \mathbb{R}\} = \{(a, b, a-b) \mid a, b \in \mathbb{R}\} .

So the span consists of vectors in $\mathbb{R}^3$ in which the third coordinate is the difference of the first and second coordinates. Notice that now one can easily decide whether or not a vector is in a span. For instance, $[1, 2, -1] \in \text{span}([1, 0, 1], [1, 1, 0], [3, 1, 2])$ since $a=1, b=2$ and $a-b$ is indeed $-1$. While $[1, 2, 3] \notin \text{span}([1, 0, 1], [1, 1, 0], [3, 1, 2])$ since $a-b=3 \neq -1$.

**Example 3.35** We describe the span of $1+x+x^2, 1-x^3, x+x^2+x^3 \in P_3$. We form the matrix