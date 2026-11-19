
c. Given that \( S \in L(\mathbb{R}^3, D_{22}) \) and
\( [S]_{\mathcal{B}_1}^{\mathcal{B}_2} = \begin{bmatrix} 1 & -1 & 1 \\ 0 & 1 & 1/2 \end{bmatrix} ,\)
find the formula for \( S \).

12. Consider the following data:

\( V = \left\{ \begin{bmatrix} a & b \\ c & a \end{bmatrix} \mid a, b, c \in \mathbb{R} \right\} ,\)

\( T \in L(V, P_2) \text{ defined by } T \begin{bmatrix} a & b \\ c & a \end{bmatrix} = (a+b-2c) + (2a+2b-4c)x + (2c-a-b)x^2 ,\)

\( B_1 = \left( \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} , \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} , \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix} \right) \text{ and } B_2 = (x, 1, x+x^2) .\)

- a. Show that \( V \) is indeed a vector space by showing it is a subspace of \( M_{22} \).

- b. Show that \( B_1 \) and \( B_2 \) are bases for \( V \) and \( P_2 \), respectively.

- c. Compute \( [T]_{\mathcal{B}_1}^{\mathcal{B}_2} :\)

- d. Use Lemma 4.4.i to compute \( T \begin{bmatrix} 1 & 1 \\ -2 & 1 \end{bmatrix} .\)

13. Consider \( T \in L(P_2, D_{22}) \) defined by

\( T(a + bx + cx^2) = \begin{bmatrix} a-b+c & 0 \\ 0 & b-a-c \end{bmatrix} .\)

and the ordered bases for \( P_2 \) and \( D_{22} \), respectively,

\( B_1 = (1+x, x-x^2, 2+x^2 ) \qquad B_2 = \left( \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix} , \begin{bmatrix} 2 & 0 \\ 0 & -3 \end{bmatrix} \right) .\)

- a. Compute \( [T]_{\mathcal{B}_1}^{\mathcal{B}_2} .\)

- b. Use Lemma 4.4.i to compute \( T(1-x+2x^2) .\)

- c. Find the formula for \( S \in L(P_2, D_{22}) \) if \( [S]_{\mathcal{B}_1}^{\mathcal{B}_2} = \begin{bmatrix} -1 & 2 & 1 \\ 1 & 0 & -2 \end{bmatrix} .\)

14. Consider \( T \in L(L_{22}, \mathbb{R}^2) \) defined by

\( T \begin{bmatrix} a & 0 \\ b & c \end{bmatrix} = [a+b, a+c] \)

and ordered bases

\( B_1 = \left( \begin{bmatrix} 1 & 0 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix} \right) \)

and \( B_2 = ([1, -2], [1, -1]) \).

- a. Compute \( [T]_{B_1}^{B_2} \).

- b. Use Lemma 4.4.i to compute

\( T \begin{bmatrix} 3 & 0 \\ 0 & 1 \end{bmatrix} \).

- c. Let \( S \in L(L_{22}, \mathbb{R}^2) \) and suppose

\( [S]_{B_1}^{B_2} = \begin{bmatrix} -3 & -2 & -3 \\ 5 & 3 & 4 \end{bmatrix} \).

Find the formula which defines \( S \).

15. Consider \( T \in L(P_3, D_{22}) \) defined by

\( T(a + bx + cx^2 + dx^3) = \begin{bmatrix} a+b+c & 0 \\ 0 & b-c-d \end{bmatrix} \).

and the ordered bases for \( P_3 \) and \( D_{22} \), respectively,

\( B_1 = (1, 1+x, 1+x+x^2, 1+x+x^2+x^3) \quad B_2 = \left( \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}, \begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix} \right) \).

- a. Compute \( [T]_{B_1}^{B_2} \).

- b. Use Lemma 4.4.i to compute \( T(3 + 2x^2 + x^3) \).

- c. Find the formula for \( S \in L(P_3, D_{22}) \) if

\( [S]_{B_1}^{B_2} = \begin{bmatrix} 1 & 0 & 1 & 0 \\ 0 & -2 & 1 & -1 \end{bmatrix} \).

16. Consider the following data:
A linear transformation \( T \in L(D_2, P_3) \) defined by

\( T \begin{bmatrix} a & 0 \\ 0 & b \end{bmatrix} = (a+b) + bx - ax^2 + (4a-2b)x^3, \)

and ordered bases

\( B_1 = \left( \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 0 & 0 \\ 0 & -1 \end{bmatrix} \right) \text{ and } B_2 = \left( 1+x^3, 1+x, x+x^3, x^2+x^3 \right). \)

- a. Verify that \( B_1 \) is indeed a basis.

- b. Compute the matrix representation \( [T]_{B_1}^{B_2} \).

- c. Using the fact that \( [T]_{B_1}^{B_2}[v]_{B_1} = [T(v)]_{B_2} \), compute

\( T \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix} . \)

- d. Find the formula defining \( S \), given that \( S: D_2 \longrightarrow P_3 \) is a linear transformation with

\( [S]_{B_1}^{B_2} = \begin{bmatrix} 2 & 1 \\ -1 & 1 \\ 0 & 0 \\ 0 & 3 \end{bmatrix} . \)

17. Consider the linear transformation \( T \in L(D_{22}, \mathbb{R}^2) \) defined by

\( T \begin{bmatrix} a & 0 \\ 0 & b \end{bmatrix} = [a+b, a-b] \)

and ordered bases

\( B_1 = \left( \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \right) \)

and \( B_2 = ([1, -2], [1, -1]) \).

- a. Compute \( [T]_{B_1}^{B_2} \).

- b. Use the fact that \( [T]_{B_1}^{B_2}[v]_{B_1} = [T(v)]_{B_2} \) to compute

\( T \begin{bmatrix} -1 & 0 \\ 0 & -3 \end{bmatrix} . \)

- c. Let \( S \in L(D_{22}, \mathbb{R}^2) \) and suppose \( [S]_{B_1}^{B_2} = \begin{bmatrix} -3 & -3 \\ 5 & 6 \end{bmatrix} \). Find the formula which defines \( S \).

18. Let \( B = (v_1, v_2, \dots, v_n) \) be an ordered basis for a vector space \( V \). Set \( B' = (cv_1, cv_2, \dots, cv_n) \) for some scalar \( c \). Prove that for any linear operator \( T \in L(V) \) we have \( [T]_B^B = [T]_{B'}^{B'} \).

19. Suppose that \( S, T \in L(V) \) for a finite dimensional vector space \( V \). Show that if \( S \circ T = 1_V \), then \( T \circ S = 1_V \).

20. Referring to Exercise 15 in Section 4.2 where we considered \( T \in L(V) \) for \( V \) a finite dimensional vector space with \( T^2 = T \) we proved that \( ker(T) \cap T(V) = \{0\} \) and \( V = ker(T) + T(V) \).

- a. Let \( v_1, \dots, v_k \) be a basis for \( ker(T) \) and \( T(u_1), \dots, T(u_m) \) be a basis for \( T(V) \). Set \( B = \{v_1, \dots, v_k, T(u_1), \dots, T(u_m) \} \). Verify that \( B \) is a basis for \( V \) (look at the proof of Theorem 3.14).

- b. Describe \( [T]_B \) using ordered basis \( B \) from part a.

21. Check that \( R, S \) in the proof of Lemma 4.4.i are linear transformations.

22. Prove parts ii,iv and v of Lemma 4.4.

## 4.4 INVERSE AND ISOMORPHISM

We now look at a special class of linear transformations which have some additional properties. Before we do this we remind the reader of some results that are valid for any functions.

### 4.4.1 Background

Definition 4.6 Let \( X \) and \( Y \) be any sets and \( f : X \longrightarrow Y \) be any function from \( X \) to \( Y \). A function \( g : Y \longrightarrow X \) is the **inverse** of \( f \) if \( g \circ f = 1_X \) and \( f \circ g = 1_Y \). In other words, for all \( x \in X \) and \( y \in Y \) we have

\( (g \circ f)(x) = x \text{ and } (f \circ g)(y) = y. \)

Example 4.20 Here is a simple example to illustrate the definition. Let \( f : \mathbb{R} \longrightarrow \mathbb{R} \) by \( f(x) = 2x - 5 \). Then the reader can check that \( f \) has inverse \( g(x) = \frac{1}{2}(x + 5) \).

In a sense, the inverse \( g \) of a function \( f \) undoes what the function \( f \) does. Below are some pertinent results concerning functions in general:

### Theorem 4.4 Let $f : X \longrightarrow Y$ be a function from a set $X$ to a set $Y$.

- i. $f$ has an inverse iff $f$ is one-to-one and maps onto $Y$.
- ii. If $f$ has an inverse, then it has exactly one.
- iii. If $f$ has an inverse, then the inverse is also one-to-one and maps onto $X$.
- iv. If $f_1$ has inverse $g_1$ and $f_2$ has inverse $g_2$, then $f_1 \circ f_2$ has an inverse, namely $g_2 \circ g_1$.

Proof 4.8 To prove i, first we assume that \( f \) has an inverse \( g \). We show \( f \) is one-to-one. We have to resort to the original definition of one-to-one, since \( f \) is not assumed to be a linear transformation. For \( x_1, x_2 \in X \), if \( f(x_1) = f(x_2) \), then \( g(f(x_1)) = g(f(x_2)) \), i.e. \( (g \circ f)(x_1) = (g \circ f)(x_2) \). By definition of inverse, this equation reduces to \( x_1 = x_2 \), and we have proved that \( f \) is one-to-one. To show that \( f \) maps onto \( Y \), take any \( y \in Y \). We have to find an \( x \in X \) such that \( f(x) = y \). The element \( x = g(y) \) does the trick, since \( f(g(y)) = (f \circ g)(y) = y \).

Now assume that \( f \) is one-to-one and maps onto \( Y \). Define a function \( g : Y \longrightarrow X \) as follows: For \( y \in Y \) find the unique \( x \in X \) such that \( f(x) = y \) (such an \( x \) exists, since \( f \) maps onto \( Y \), and it is unique, since \( f \) is one-to-one). We then define \( g(y) = x \) (i.e. the \( x \) that we found above). We prove that this \( g \) is the inverse of \( f \). First, for any \( y \in Y \), we have \( (f \circ g)(y) = f(g(y)) = f(x) = y \). Second, take any \( x \in X \). Set \( y = f(x) \). Note that by definition of \( g \), we have that \( g(y) = x \). Hence, \( (g \circ f)(x) = g(f(x)) = g(y) = x \).

To prove ii, suppose that \( g_1 \) and \( g_2 \) are inverses of \( f \). We will show that \( g_1 = g_2 \) and so \( f \) has only one inverse (if it exists). For any \( y \in Y \), since \( f \) is one-to-one and maps onto \( Y \) there is a unique \( x \in X \) such that \( f(x) = y \). Then

\( g_1(y) = g_1(f(x)) = (g_1 \circ f)(x) = x = (g_2 \circ f)(x) = g_2(f(x)) = g_2(y). \)

We leave the proof of iii and iv as exercises.

Because of the fact that when an inverse exists there is only one, we can assign it notation without any confusion. The inverse of \( f \) will be denoted by \( f^{-1} \). Take note that this is simply notation and should not be taken literally as \( 1/f \).

### 4.4.2 Inverse

We now restate the definition of inverse in the context of linear transformations.

### Definition 4.7 Let \( V \) and \( W \) be vector spaces with \( T \in L(V, W) \). The function \( T^{-1} : W \longrightarrow V \) is the inverse of \( T \), if \( T^{-1} \circ T = 1_V \) and \( T \circ T^{-1} = 1_W \). If \( T \) is one-to-one and maps onto \( W \) (or equivalently has an inverse), we say that \( T \) is invertible.
