- there exists an invertible \( P \in \mathcal{M}(\mathbb{C}^n) \), such that

\( PDP^{-1} = \begin{pmatrix} \rho & 0 & \cdots & 0 \\ 0 & \lambda_1 & & \\ \vdots & & \ddots & \\ 0 & & & \lambda_{n-1} \end{pmatrix} \)

where \( \lambda_j \) are the eigenvalues of \( \tilde{L} \), which are distinct from \( \rho \).

- there exists an \( r \in \mathbb{N} \) that satisfies \( N^r = 0 \).

We can also use the Jordan form of the matrix \( \tilde{L} \), which is of the form

\(\begin{pmatrix} \rho & 0 & \cdots & 0 \\ 0 & \mathcal{J}_1 & & \\ \vdots & & \ddots & \\ 0 & & & \mathcal{J}_\ell \end{pmatrix}\)

where the upper left-hand block has a size of \( 1 \times 1 \) and the blocks \( \mathcal{J}_k \) are of the form

\(\mathcal{J}_k = \begin{pmatrix} \lambda & 1 & 0 & \cdots & 0 \\ 0 & \lambda & 1 & & \\ \vdots & & \ddots & \ddots & \\ 0 & & & \lambda & 1 \\ 0 & \cdots & 0 & 0 & \lambda \end{pmatrix}\)

with \( \lambda \), an eigenvalue of \( \tilde{L} \).