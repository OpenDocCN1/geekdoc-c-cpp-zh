+   h. \( T \in L(U_{22}, \mathbb{R}^2) \) defined by
+   
+   \[ T \begin{bmatrix} a & b \\ 0 & c \end{bmatrix} = [a+b, 2a-c]. \]

+   i. \( T \in L(\mathbb{R}^3, P_2) \) defined by
+   
+   \[ T[a, b, c] = (a+2b-c) + (a-b+2c)x + (4a-b+5c)x^2. \]

+   7. Prove that if \( T : W \longrightarrow W \) is a linear transformation with \( \dim(V) = \dim(W) \), then \( T \) is one-to-one iff \( T \) maps onto \( W \).

+   8. Prove that \( T \) is one-to-one iff whenever \( v_1, \dots, v_k \in V \) are linearly independent, then \( T(v_1), \dots, T(v_k) \) are linearly independent in \( W \).

+   9. Prove that (assuming \( \dim(V) < \infty \)), \( T \) maps onto \( W \) iff whenever \( v_1, \dots, v_k \in V \) span \( V \), then \( T(v_1), \dots, T(v_k) \) span \( W \).

+   10. Let \( T \in L(V, W) \) and \( U \) a subspace of \( W \). Define the **inverse image** of \( T \) in \( U \),
+   
+   \[ T^{-1}(U) = \{ v \in V \mid T(v) \in U \}. \]

+   a. Show that \( T^{-1}(U) \) is a subspace of \( V \).

+   b. What can be said about \( T^{-1}(\{w\}) \), any \( w \in W \), if \( T \) is one-to-one?

+   11. Let \( U \) be a subspace of a finite dimensional vector space \( V \) and \( W \) any other vector space with dimension at least 1. Construct a \( T \in L(V, W) \) such that \( \ker(T) = U \).

+   12. Let \( T \in L(U, V) \) and \( S \in L(V, W) \). Show that \( \ker(T) \subseteq \ker(S \circ T) \) and use this to show that \( \dim((S \circ T)(U)) \leq \dim(T(U)) \).

+   13. Let \( S, T \in L(V) \). Show that \( (S \circ T)(V) \subseteq S(V) \) and use this to show that \( \dim(\ker(S)) \leq \dim(\ker(S \circ T)) \).

+   14. Let \( A \in M_{mn} \) and \( B \in M_{mr} \).

+   a. Prove that \( rk(AB) \leq rk(A) \).
+   (hint: Consider the linear transformations defined by multiplication on the left by a matrix)

+   b. Prove that \( rk(AB) \leq rk(B) \).

+   c. Conclude that \( rk(AB) \leq \min \{ rk(A), rk(B) \} \).

+   15. Let \( T \in L(V) \) for \( V \) a finite dimensional vector space with \( T^2 = T \) (i.e. \( T(T(v)) = T(v) \) for all \( v \in V \)).