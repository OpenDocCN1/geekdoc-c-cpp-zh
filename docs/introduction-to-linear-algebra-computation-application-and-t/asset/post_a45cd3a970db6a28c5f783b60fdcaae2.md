

## Corollary 3.1 Let $v_1, \dots, v_n$ be vectors in a vector space $V$.

- i. If $X$ is a subset of the set $\{v_1, \dots, v_n\}$, then $\text{span}(X) \subseteq \text{span}(v_1, \dots, v_n)$.
- ii. The subspace $\text{span}(v_1, \dots, v_n)$ equals the intersection of all subspaces containing the vectors $v_1, \dots, v_n$.

## Proof 3.10 By Lemma 3.3 i,

$X \subseteq \{v_1, \dots, v_n\} \subseteq \text{span}(v_1, \dots, v_n)$.

By Lemma 3.3.iii, since $\text{span}(X)$ is the smallest subspace containing $X$, it follows that $\text{span}(X) \subseteq \text{span}(v_1, \dots, v_n)$.

To prove ii, we have seen that the intersection of a collection of subspaces is itself a subspace. Hence, the intersection of all subspaces containing $v_1, \dots, v_n$ (let's call it $U$) is a subspace. Certainly this $U$ contains $v_1, \dots, v_n$ since each of its constituents in the intersection does so. Thus, by Lemma 3.3.iii, $\text{span}(v_1, \dots, v_n) \subseteq U$. For the reverse inclusion, since $\text{span}(v_1, \dots, v_n)$ is a subspace containing $v_1, \dots, v_n$, it is certainly contained in the intersection of all such subspaces (see Exercise 15), namely $U$.

## Definition 3.10 A set of vectors $v_1, \dots, v_n \in V$ spans a vector space $V$ if $\text{span}(v_1, \dots, v_n) = V$, i.e. the vectors $v_1, \dots, v_n$ generate all the vectors in $V$ (recall that the span of a set of vectors is a subspace of $V$ which is not necessarily the entire vector space $V$).

## Example 3.31 Consider the vectors $i, j, k \in \mathbb{R}^3$. One computes $\text{span}(i, j, k) = \mathbb{R}^3$ and so $i, j, k$ span $\mathbb{R}^3$.

We add yet another extension of Theorem 3.7.

## Theorem 3.8 For an $n \times n$ square matrix $A$ the following are equivalent:

- i. $A$ is invertible.
- ii. $A$ is equivalent to $I$.
- iii. The linear system $AX = B$ has a unique solution for any $B \in \mathbb{R}^n$.
- iv. $A$ is a product of elementary matrices.
- v. The linear system $AX = 0$ has only the trivial solution.
- vi. $\text{rk}(A) = n$.
- vii. $|A| \neq 0$.
- viii. The columns (or rows) of $A$ are linearly independent in $\mathbb{R}^n$.
- ix. The span of the columns (or rows) of $A$ equals all of $\mathbb{R}^n$.

## Proof 3.11 Set \( A = [c_1 \cdots c_n] \) viewed in columns. We will show that viii is equivalent to iii. First assume iii is true and show that span\((c_1, \dots, c_n) = \mathbb{R}^n\). It's enough to show that any \( B \in \mathbb{R}^n \) is an element of span\((c_1, \dots, c_n)\). Since, by assumption, \( AX = B \) has a solution, there exists \( X_0 = [a_1, \dots, a_n] \in \mathbb{R}^n \) such that \( AX_0 = B \). Now by Exercise 1.2, \( a_1c_1 + \cdots + a_nc_n = B \) which by definition implies that \( B \in \text{span}(c_1, \dots, c_n) \). We leave the proof of viii implies iii as an exercise.

## Example 3.32 A simple example which illustrates Theorem 3.8 nicely is the matrix \( A = I_3 \). Certainly, \( A \) is invertible, since \( |A| = 1 \neq 0 \). Furthermore, the rows (or columns) span \( \mathbb{R}^3 \), since the rows (or columns) are \(\vec{i}, \vec{j}, \vec{k}\).

The next Lemma, besides its theoretical usefulness, gives us a method for computing the span of a collection of vectors. First, we make the following definition:

## Definition 3.11 Let \( v, v_1, \dots, v_n \in V \) a vector space. We say \( v \) is **linearly dependent** on \( v_1, \dots, v_n \) if there exist scalars \( a_1, \dots, a_n \) such that \( v = a_1v_1 + \cdots + a_nv_n \). Otherwise, \( v \) is **linearly independent** of \( v_1, \dots, v_n \).

## Example 3.33 \( 1 - x - 2x^2 \) is linearly dependent on \( 1 + x, x + x^2 \) since \( 1 - x - 2x^2 = (1)(1 + x) + (-2)(x + x^2) \).

Another way to phrase the definition above is \( v \) is linearly dependent on \( v_1, \dots, v_n \) iff \( v \in \text{span}(v_1, \dots, v_n) \). The next lemma links the two notions of linear dependence we have seen. The proof is left as an exercise.

## Lemma 3.4 Let \( v_1, \dots, v_n \in V \) a vector space. Then \( v_1, \dots, v_n \) are linearly dependent iff there exists a \( v_i \in \{v_1, \dots, v_n\} \) such that \( v_i \) is linearly dependent on \( v_1, \dots, v_{i-1}, v_{i+1}, \dots, v_n \).

Now we prove the lemma we had mentioned earlier.

## Lemma 3.5 Let \( v_1, \dots, v_n \in V \) a vector space. If \( v_1 \) is linearly dependent on \( v_2, \dots, v_n \), then span\((v_1, \dots, v_n) = \text{span}(v_2, \dots, v_n)\).

## Proof 3.12 The fact that span\((v_2, \dots, v_n) \subseteq \text{span}(v_1, \dots, v_n)\) follows from Corollary 3.1.i. For the reverse inclusion, take any \( a_1v_1 + \cdots + a_nv_n \in \text{span}(v_1, \dots, v_n) \). Since \( v_1 \) is linearly dependent on \( v_2, \dots, v_n \), there exist scalars \( b_2, \dots, b_n \) such that \( v_1 = b_2v_2 + \cdots + b_nv_n \). Hence,

\[
a_1v_1 + a_2v_2 + \cdots + a_nv_n = a_1(b_2v_2 + \cdots + b_nv_n) + a_2v_2 + \cdots + a_nv_n = (a_1b_2 + a_2)v_2 + \cdots + (a_1b_n + a_n)v_n \in \text{span}(v_2, \dots, v_n).
\]

Lemma 3.5 says that we may drop a linearly dependent vector from a list of vectors without reducing the size of the span. Another way to express this is that linearly dependent vectors make no real contribution to the size of the span. By repeating this process, assuming there is at least one non-zero vector, we can reduce the set of vectors to a linearly independent set of vectors which has the same span as the original set of vectors. We call this reduced set of linearly independent vectors the **necessary generators** (later we will see that they form what we will call a **basis** for the span).

The procedure which follows illustrates an algorithm for giving a nice description of the span of a collection of vectors in $\mathbb{R}^n$. $P$ or $M_{mn}$. The idea is that first we insert the vectors into the rows of a matrix (just as we had inserted them as columns to check linear independence), then we put this matrix in reduced row-echelon form. The process of row reducing will eliminate any linearly dependent vectors and the resulting non-zero rows will be the necessary generators of the span of the original vectors. See Section 3.6, Corollary 3.3 for a more formal explanation for why this process works.

## Example 3.34 We describe the span of $[1, 0, 1], [1, 1, 0], [3, 1, 2] \in \mathbb{R}^3$. First we form the matrix

\[
\begin{bmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 3 & 1 & 2 \end{bmatrix} \text{ which reduces to } \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & -1 \\ 0 & 0 & 0 \end{bmatrix}.
\]

Hence, the necessary generators are $[1, 0, 1], [0, 1, -1]$ and

\[
\text{span}([1, 0, 1], [1, 1, 0], [3, 1, 2]) = \text{span}([1, 0, 1], [0, 1, -1])
\]

\[
= \{a[1, 0, 1] + b[0, 1, -1] \mid a, b \in \mathbb{R}\} = \{(a, b, a-b) \mid a, b \in \mathbb{R}\}.
\]

So the span consists of vectors in $\mathbb{R}^3$ in which the third coordinate is the difference of the first and second coordinates. Notice that now one can easily decide whether or not a vector is in a span. For instance, $[1, 2, -1] \in \text{span}([1, 0, 1], [1, 1, 0], [3, 1, 2])$ since $a=1, b=2$ and $a-b$ is indeed $-1$. While $[1, 2, 3] \notin \text{span}([1, 0, 1], [1, 1, 0], [3, 1, 2])$ since $a-b=3 \neq -1$.

## Example 3.35 We describe the span of $1+x+x^2, 1-x^3, x+x^2+x^3 \in P_3$. We form the matrix

\[
\begin{bmatrix} 1 & 1 & 1 & 0 \\ 1 & 0 & 0 & -1 \\ 0 & 1 & 1 & 1 \end{bmatrix} \text{ which reduces to } \begin{bmatrix} 1 & 0 & 0 & -1 \\ 0 & 1 & 1 & 1 \\ 0 & 0 & 0 & 0 \end{bmatrix}.
\]

Hence, the necessary generators are \(1-x^3, x+x^2+x^3\) and

\[
\text{span}(1+x+x^2, 1-x^3, x+x^2+x^3) = \text{span}(1-x^3, x+x^2+x^3)
\]

\[
= \{a(1-x^3) + b(x+x^2+x^3) \mid a, b \in \mathbb{R}\} = \{a+bx+bx^2+(b-a)x^3 \mid a, b \in \mathbb{R}\}.
\]

Again, \(1-2x-2x^2-3x^3\) is in the span while vectors like \(1-2x-2x^2+x^3\) and \(1-2x-x^2-3x^3\) are not.

## Example 3.36 We describe the span of

\[
\begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 0 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix} \in M_{22}.
\]

Form the matrix

\[
\begin{bmatrix} 1 & 1 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & -1 & 1 & 0 \end{bmatrix} \text{ which reduces to } \begin{bmatrix} 1 & 0 & 1 & 0 \\ 0 & 1 & -1 & 0 \\ 0 & 0 & 0 & 0 \end{bmatrix}.
\]

Hence, the necessary generators are

\[
\begin{bmatrix} 1 & 0 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 0 & 0 \\ -1 & 0 \end{bmatrix}
\]

and the span equals

\[
\left\{ a \begin{bmatrix} 1 & 0 \\ 1 & 0 \end{bmatrix} + b \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix} : a, b \in \mathbb{R} \right\}
\]

\[
= \left\{ \begin{bmatrix} a & b \\ a-b & 0 \end{bmatrix} : a, b \in \mathbb{R} \right\}.

