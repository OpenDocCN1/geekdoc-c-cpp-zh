projection matrix \( P \) that projects onto the nullspace of the gradients of the binding constraints is then given as \( P = I - M'(MM')^{-1}M \), and the direction vector \( d \) is then given as \( d = -Pc \). Notice that \( Md = -MPc \), which by the formula for \( P \) gives \( Md = -Mc + MM'(MM')^{-1}Mc = 0 \). Hence, \( Md = 0 \), and so \( d = 0 \) since \( M \) is nonsingular. \(\square\)

b. Let \( u^t = [u_0^t \ u_1^t] \), where \( u_0 \) and \( u_1 \) are \( m \times 1 \) and \( (n-m) \times 1 \) vectors, respectively. The vector \( u_0 \) is associated with the equality constraints \( Ax = b \), while the vector \( u_1 \) is associated with the \( n-m \) nonnegativity constraints, \( x_j \ge 0 \) corresponding to the nonbasic variables. The equation \( u = -(MM')^{-1}Mc \) can be rewritten as \( MM'u = -Mc \), which by the structure of the matrix \( M \) and the vector \( u \) gives the following system:

```
\( AA'u_0 - AE'u_1 = -Ac \) (1a)

\( -EAu_0 + EE'u_1 = Ec. \) (1b)
```

If \( A = [B \ N] \), where \( B \) is an \( m \times m \) invertible matrix, and \( c' = [c'_B \ c'_N] \), then \( AA' = BB' + NN' \), \( AE' = N \), \( EE' = I_{n-m} \), and \( Ec = c'_N \).

Therefore, we can rewrite the system of Equation (1) as

```
\( BB'u_0 + NN'u_0 - Nu_1 = -Bc_B - Nc_N \) (2a)

\( -N'u_0 + u_1 = c_N. \) (2b)
```

By premultiplying (2b) by the matrix \( N \), and adding the resulting equation to (29), we obtain \( BB'u_0 = -Bc_B \). That is, \( u_0 = -(B')^{-1}c_B \), which further gives \( u_1 = c_N - N'(B')^{-1}c_B \). Thus, \( u'_0 = -c'_B B^{-1} \) and \( u'_1 = c'_N - c'_B B^{-1}N \). This means that the \( j \)th entry of the vector \( u_1 \) is simply the value of the reduced cost