+   c. Let \( S \in L(D_{22}, \mathbb{R}^2) \) and suppose \( [S]_{B_1}^{B_2} = \begin{bmatrix} -3 & -3 \\ 5 & 6 \end{bmatrix} \). Find the formula which defines \( S \).

+   18. Let \( B = (v_1, v_2, \dots, v_n) \) be an ordered basis for a vector space \( V \). Set \( B' = (cv_1, cv_2, \dots, cv_n) \) for some scalar \( c \). Prove that for any linear operator \( T \in L(V) \) we have \( [T]_B^B = [T]_{B'}^{B'} \).

+   19. Suppose that \( S, T \in L(V) \) for a finite dimensional vector space \( V \). Show that if \( S \circ T = 1_V \), then \( T \circ S = 1_V \).

+   20. Referring to Exercise 15 in Section 4.2 where we considered \( T \in L(V) \) for \( V \) a finite dimensional vector space with \( T^2 = T \) we proved that \( ker(T) \cap T(V) = \{0\} \) and \( V = ker(T) + T(V) \).

+   a. Let \( v_1, \dots, v_k \) be a basis for \( ker(T) \) and \( T(u_1), \dots, T(u_m) \) be a basis for \( T(V) \). Set \( B = \{v_1, \dots, v_k, T(u_1), \dots, T(u_m) \} \). Verify that \( B \) is a basis for \( V \) (look at the proof of Theorem 3.14).

+   b. Describe \( [T]_B \) using ordered basis \( B \) from part a.

+   21. Check that \( R, S \) in the proof of Lemma 4.4.i are linear transformations.

+   22. Prove parts ii,iv and v of Lemma 4.4.

# 4.4 INVERSE AND ISOMORPHISM

We now look at a special class of linear transformations which have some additional properties. Before we do this we remind the reader of some results that are valid for any functions.

# 4.4.1 Background

Definition 4.6 Let \( X \) and \( Y \) be any sets and \( f : X \longrightarrow Y \) be any function from \( X \) to \( Y \). A function \( g : Y \longrightarrow X \) is the **inverse** of \( f \) if \( g \circ f = 1_X \) and \( f \circ g = 1_Y \). In other words, for all \( x \in X \) and \( y \in Y \) we have

\( (g \circ f)(x) = x \text{ and } (f \circ g)(y) = y. \)

Example 4.20 Here is a simple example to illustrate the definition. Let \( f : \mathbb{R} \longrightarrow \mathbb{R} \) by \( f(x) = 2x - 5 \). Then the reader can check that \( f \) has inverse \( g(x) = \frac{1}{2}(x + 5) \).

In a sense, the inverse \( g \) of a function \( f \) undoes what the function \( f \) does. Below are some pertinent results concerning functions in general: