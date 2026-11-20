A symmetric \( n \times n \) matrix \( X \) is PSD (Positive Semidefinite) if all eigenvalues are nonnegative.

Equivalently, \(\exists m \times n\) matrix \( V \) where \( X = V^T V \) for some \( m \le n \)

Thus, can view \( V^T \) as \( n \) vectors in \( \mathbb{R}^m \) & \( X \) is the Pairwise Dot product.

SDP = semidefinite program: \( n^2 \) variables \( x_{ij} \) for \( 1 \le i,j \le n \)

\(\max \sum_{i,j} c_{ij} x_{ij}\)
\(\text{s.t. } \sum_{i,j} a_{ijk} x_{ij} = b_k \quad \forall k\)
\( x_{ij} = x_{ji} \quad \forall i,j \)
\( X = (x_{ij}) \succeq 0 \).

SDP's can be solved in poly-time