3. Let \( V = P_2 \) with \( U = \text{span}(1+x) \). Note that \( \phi \in V^* \) is in \( U^\circ \) exactly when \( \phi(1+x) = 0 \). Extend \( 1+x \) to a basis for \( V \) by adding the vector \( 1, x, x^2 \) and row reducing

```
\(\begin{bmatrix} 1 & 1 & 0 & 0 \\ 1 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} \text{ which reduces to } \begin{bmatrix} 1 & 0 & 1 & 0 \\ 0 & 1 & -1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} \).
```

Thus, by identifying the pivots of the reduced row-echelon form we see that the extended basis is \( B = (1+x, 1, x^2) \). Therefore, \( \phi \in U^\circ \) if \( \phi(1+x) = 0 \) while \( \phi(1) \) and \( \phi(x^2) \) can equal whatever we like, say \( \phi(1) = d \in \mathbb{R} \) and \( \phi(x^2) = e \in \mathbb{R} \). Find the coordinates of \( a + bx + cx^2 \in V \) with respect to \( B = (1+x, 1, x^2) \) by row reducing

```
\(\begin{bmatrix} 1 & 1 & 0 & 0 & | & a \\ 1 & 0 & 0 & 0 & | & b \\ 0 & 0 & 0 & 1 & | & c \end{bmatrix} \text{ which reduces to } \begin{bmatrix} 1 & 0 & 0 & 0 & | & b \\ 0 & 1 & 0 & 0 & | & a-b \\ 0 & 0 & 0 & 1 & | & c \end{bmatrix} \).
```

Therefore,
\(\phi(a + bx + cx^2) = b\phi(1+x) + (a-b)\phi(1) + c\phi(x^2) = d(a-b) + ec.\)

If we define \( \phi_1 \in V^* \) by \( \phi_1(a + bx + cx^2) = a - b \) and \( \phi_2(a + bx + cx^2) = c \), then we see that \( U^\circ = \text{span}(\phi_1, \phi_2) \).

Notice that in all these examples above there is a relationship between the dimension of \( U \), \( V \) and \( U^\circ \) which leads to the following result:

# **Theorem 4.18 (Annihilator Dimension Theorem)** If \( U \) is a subspace of a finite dimensional vector space, then

```
\(\dim U^\circ = \dim V - \dim U.\)
```

**Proof 4.30** Consider the inclusion linear transformation \( T \in L(U, V) \) defined by \( T(u) = u \) for all \( u \in U \). Then \( T^* \in L(V^*, U^*) \) is defined by \( T^*(\phi) = \phi \circ T \) which is the map \( \phi \) restricted to \( U \). First note that \( \ker T^* = T^*(U)^\circ = U^\circ \). Second \( T^* \) maps onto \( U^* \), since for any \( \phi \in U^* \), define \( \psi \in V^* \) to be the linear functional that agrees with \( \phi \) on \( U \) and equals 0 elsewhere (in the usual way by extending a basis for \( U \) to a basis for \( V \)). Now by Theorem 4.2, Theorem 4.14 and our work above,

```
\(\dim V = \dim V^* = \dim(\ker T^*) + \dim(T^*(V^*)) = \dim U^\circ + \dim U^* = \dim U^\circ + \dim U.\)
```