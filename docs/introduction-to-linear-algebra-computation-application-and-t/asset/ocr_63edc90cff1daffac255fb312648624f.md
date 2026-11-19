= 1 + [(a_1 + a_2)(b_1 + b_2)]x = 1 + (a_1b_1 + a_1b_2 + a_2b_1 + a_2b_2)x

with the right-hand side of property a

\( T \begin{bmatrix} a_1 & 0 \\ 0 & b_1 \end{bmatrix} + T \begin{bmatrix} a_2 & 0 \\ 0 & b_2 \end{bmatrix} = 1 + (a_1b_1)x + 1 + (a_2b_2)x \)
\( = 2 + (a_1b_1 + a_2b_2)x. \)

There is no need for a specific counter-example here, since the failure of this property is true in general. Indeed, in the first computation the constant coefficient is always 1, while in the second it is always 2.

**Example 4.8** Consider the map \( T : M_{nn} \longrightarrow \mathbb{R} \) by \( T(A) = |A| \). We show property a. fails. Set \( n = 2 \) and observe that \( T(E_{11} + E_{22}) = T(I_2) = 1 \) while \( T(E_{11}) + T(E_{22}) = 0 + 0 = 0 \).

We end this section with some basic properties of linear transformations. First, let's establish a convenient notation. Let \( V \) and \( W \) be vector spaces. Then

\( L(V, W) = \{T : V \longrightarrow W \mid T \text{ is a linear transformation} \}. \)

**Theorem 4.1** Let \( V \) and \( W \) be vector spaces with \( v_1, v_2, \dots, v_n \in V \), \( S, T \in L(V, W) \), and scalars \( a, a_1, \dots, a_n \). Then

+   i. \( T(0v) = 0w \).
+   
+   ii. \( T(-v) = -T(v) \).
+   
+   iii. \( T(a_1v_1 + \cdots + a_nv_n) = a_1T(v_1) + \cdots + a_nT(v_n) \).
+   
+   iv. \( S + T \in L(V, W) \) where \( S + T \) is the map defined by \( (S + T)(v) = S(v) + T(v) \).
+   
+   v. \( aT \in L(V, W) \) where \( (aT)(v) = aT(v) \).

**Proof 4.1** We prove some of the items and leave the rest as exercises. To prove i, notice

\( T(0v) = T(00v) = 0T(0v) = 0w. \)

The proof of iii is by induction. To prove v, we need to verify for \( aT \) the two parts of the definition for linear transformation. For part a,

\( (aT)(v_1 + v_2) = aT(v_1 + v_2) = a(T(v_1) + T(v_2)) \)
\( = aT(v_1) + aT(v_2) = (aT)(v_1) + (aT)(v_2). \)