# Proof 7.5 First we show the existence of $C$. For $u, v \in \mathbb{R}^n$ set $u = [a_1, \dots, a_n]$ and $v = [b_1, \dots, b_n]$. Then

$(u|v) = (a_1 e_1 + \cdots + a_n e_n | b_1 e_1 + \cdots + b_n e_n) = \sum_{i,j=1}^n a_i (e_i | e_j) b_j$.

Set $c_{ij} = (e_i | e_j)$ and $C = [c_{ij}]$. Then $u^T C v = (u|v)$. Furthermore, $C$ is symmetric since the bilinear map is symmetric. Indeed, $c_{ij} = (e_i | e_j) = (e_j | e_i) = c_{ji}$. To prove uniqueness, suppose $C'$ was another symmetric matrix satisfying $(u|v) = u^T C' v$ for all $u, v \in \mathbb{R}^n$. Set $D = [d_{ij}] = C - C'$. Then $u^T D v = 0$ for all $u, v \in \mathbb{R}^n$ and in particular, for all $1 \le i, j \le n$ we have $d_{ij} = e_i^T D e_j = 0$. Hence, $D = 0_{n \times n}$ and $C = C'$.

Statement 2 is left as an exercise.

# Example 7.11 Refer back to Example 7.10.4 where $V = \mathbb{R}^2$ with symmetric bilinear map $((a_1, a_2) | [b_1, b_2]) = a_1 b_1 - a_1 b_2 - a_2 b_1 + 4 a_2 b_2$. Following the proof and looking at the coefficients of $q$ we see that

$C = \begin{bmatrix} 1 & -1 \\ -1 & 4 \end{bmatrix}$.

# Example 7.12 Suppose $C = \begin{bmatrix} 1 & 2 & -1 \\ 2 & 0 & 3 \\ -1 & 3 & -2 \end{bmatrix}$ for a symmetric bilinear map on $\mathbb{R}^3$.

Then

$((a_1, a_2, a_3) | [b_1, b_2, b_3]) = a_1 b_1 + 2 a_1 b_2 - a_1 b_3 + 2 a_2 b_1 + 3 a_2 b_3 - a_3 b_1 + 3 a_3 b_2 - 2 a_3 b_3$.

The reader should take note of the relationship between entries in $C$ and the coefficient of each term $a_i b_j$, namely $c_{ij}$. 

A more general result of the above theorem (left as an exercise), is that for any finite dimensional vector space $V$ with a symmetric bilinear map $(*|*)$ and any basis $B$ for $V$ there exists a unique symmetric matrix $C$ such that $(u|v) = [u]_B^T C [v]_B$.

Another important observation is that given a quadratic form $q$ we can recover the symmetric bilinear map. This follows from the fact that $(u|v) = \frac{1}{4}(q(u+v) - q(u-v))$ (left as an exercise, see Lemma 5.1.c). We also point out that an easier way to find the symmetric bilinear map is to note that the matrix $C$ for a symmetric bilinear map is one and the same as the matrix $Q$ for the associated quadratic form (exercise).

# Example 7.13 Let $V = \mathbb{R}^2$ with quadratic form $q(a_1, a_2) = 3a_1^2 + 4a_1 a_2 - a_2^2$. We could find the symmetric bilinear map by computing

$((a_1, a_2) | [b_1, b_2]) = \frac{1}{4}(q(a_1 + b_1, a_2 + b_2) - q(a_1 - b_1, a_2 - b_2)) \quad etc.$