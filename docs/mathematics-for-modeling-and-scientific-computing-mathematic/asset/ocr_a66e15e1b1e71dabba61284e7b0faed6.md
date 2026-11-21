or, developing \(\xi^{n+1} = \xi^n - \Delta t(\theta^n + \Delta t\xi^n) = (1 - \Delta t^2)\xi^n - \Delta t\theta^n\),

```
\(\Theta^{n+1} = S\Theta^n, \quad S = \begin{pmatrix} 1 & \Delta t \\ -\Delta t & 1 - \Delta t^2 \end{pmatrix}.\) [1.36]
```

An interesting fact is that the matrix S satisfies \(S^T J S = J\): we say that it is a symplectic matrix and that the scheme (1.36) is symplectic. Moreover, with [1.35], we compute

```
\(\begin{pmatrix} 1 & 0 \\ \Delta t & 1 \end{pmatrix} \Theta^{n+1} \cdot \Theta^{n+1} = \begin{pmatrix} 1 & \Delta t \\ 0 & 1 \end{pmatrix} \Theta^n \cdot \Theta^{n+1} = \Theta^n \cdot \begin{pmatrix} 1 & 0 \\ \Delta t & 1 \end{pmatrix} \Theta^{n+1} = \Theta^n \cdot \begin{pmatrix} 1 & \Delta t \\ 0 & 1 \end{pmatrix} \Theta^n\)
\(= \Theta^n \cdot \begin{pmatrix} 1 & \Delta t \\ 0 & 1 \end{pmatrix} \Theta^n = \begin{pmatrix} 1 & \Delta t \\ \Delta t & 1 \end{pmatrix} \Theta^n \cdot \Theta^n\)
\(= |\theta^n|^2 + |\xi^n|^2 + \Delta t \theta^n \xi^n = \bar{H}(\theta^n, \xi^n)\)
\(= |\theta^{n+1}|^2 + |\xi^{n+1}|^2 + \Delta t \theta^{n+1} \xi^{n+1} = \bar{H}(\theta^{n+1}, \xi^{n+1}).\)
```

Therefore, the analysis of numerical schemes for Hamiltonian systems relies on an adequate understanding of the properties of symplectic matrices.

# 1.3.2. Symplectic matrices; symplectic schemes

We begin by presenting antisymmetric bilinear forms and matrices.

DEFINITION 1.7.- Let \(f : \mathbb{C}^N \times \mathbb{C}^N \rightarrow \mathbb{C}\) be a bilinear form. We say that
- \(f\) is *alternating* if for all \(x \in \mathbb{C}^N, f(x, x) = 0\);
- \(f\) is *antisymmetric* if for all \(x, y \in \mathbb{C}^N, f(x, y) = -f(y, x)\);
- an antisymmetric form \(f\) is *non-degenerate* if for all \(x \in \mathbb{C}^N \setminus \{0\}\), the set \(\{y \in \mathbb{C}^N, f(x, y) = 0\}\) is not all \(\mathbb{C}^N\).

# LEMMA 1.12.- An alternating form is antisymmetric.

PROOF.- We compute \(f(x+y, x+y) = 0 = f(x, x) + f(y, y) + f(x, y) + f(y, x) = 0 + f(x, y) + f(y, x) = 0.\)

PROPOSITION 1.7.- Let \(A \in \mathcal{M}_N(\mathbb{C})\) be an antisymmetric matrix: \(A^T = -A\). We can associate it with the alternating form

```
\(f(x, y) = \sum_{j,k=1}^N A_{j,k} x_k y_j.\)
```