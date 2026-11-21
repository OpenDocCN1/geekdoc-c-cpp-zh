These equations involve the 3J + 2 components of vectors $U^{(J)}$, $V^{(J)}$, $P^{(J)}$ and the four terms imposed by the boundary conditions: there are as many equations as unknowns. In order to describe this system in the matrix form, we introduce the matrix with $(J + 1)$ columns and $J$ rows:

![](bbox=[0.106, 0.206, 0.893, 0.376])

Its transpose is thus the matrix with $J$ columns and $(J + 1)$ rows:

![](bbox=[0.106, 0.426, 0.893, 0.626])

In particular, we have

+   - for \( j \in \{1, ..., J\} \), the \( j \)th component of \( BP^{(J)} \) is \( p_{j+1/2} - p_{j-1/2} \);

+   - for \( j \in \{0, ..., J\} \), the \( (j+1) \)th component of \( B^T U^{(J)} \) is \( u_j - u_{j+1} \).