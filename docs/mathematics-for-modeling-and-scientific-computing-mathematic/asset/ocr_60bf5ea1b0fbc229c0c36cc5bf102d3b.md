Let \( J \in \mathbb{N} \setminus \{0\} \). For \( n, j \in \mathbb{N} \), we write \( \psi_{n,j}^j = \sin(\pi j n / (J+1)) \), which satisfies

```
\(\psi_{n,J}^0, J = 0 = \psi_{n,J+1}^{J+1}, \quad \psi_{n,J+1}^{j\ell+(J+1)} = (-1)^\ell \psi_{n,J}^j \quad \text{for any } \ell \in \mathbb{N}\)
```

and for \( j \in \{1, \dots, J\} \), \( \psi_{n,J}^j = \psi_n(j/(J+1)) \).

We thus evaluate the matrix \(\mathbb{A}\) on the vector \(\psi_{n,J} = (\psi_{n,J}^1, \dots, \psi_{n,J}^J)\). We have

```
\( k(J+1)^2(-\psi_{n,J}^{j+1} - \psi_{n,J}^{j-1} + 2\psi_{n,J}^j) \)
\( = k(J+1)^2 \text{Im} \left( 2e^{i\pi j n / (J+1)} \left( 1 - \cos \left( \pi \frac{n}{J+1} \right) \right) \right) \)
\( = 4k(J+1)^2 \sin^2 \left( \frac{\pi n}{2(J+1)} \right) \sin \left( \frac{\pi j n}{J+1} \right) \)
\( = 4k(J+1)^2 \sin^2 \left( \frac{\pi n}{2(J+1)} \right) \psi_{n,J}^j. \)
```

Therefore, the matrix \(\mathbb{A} \in \mathcal{M}_J\) has \( J \) distinct eigenvalues

```
\(\lambda_1 = 4k(J+1)^2 \sin^2 \left( \frac{\pi}{2(J+1)} \right) \dots \lambda_J = 4k(J+1)^2 \sin^2 \left( \frac{J\pi}{2(J+1)} \right)\)
```

associated with the eigenvectors \(\psi_{n,J}, n \in \{1, \dots, J\}\).

In particular, note that the conditioning of \(\mathbb{A}\) degrades when the discretization step tends to 0 because

```
\(\text{cond}(\mathbb{A}) = \lambda_J / \lambda_1 \underset{J \to \infty}{\sim} 4J^2 / \pi^2.\)
```

In practice, poor conditioning is not necessarily all that bad: we often use “regular” second members, in the sense that they are described by a small number of basis function \(\psi_n\) (this is to say, we have an estimate of the type \(\|f - \sum_{n=0}^N c_j(n)\psi_n\|_{L^2} \le CN^{-r}\), with \(c_J(n) = \int_0^1 f(x)\psi_n(x) \, dx\)). The stability estimate is therefore far more favorable than that involving conditioning.

NOTE 2.6.- The construction of the approximation can be generalized easily to higher dimensions by arguing coordinate by coordinate. For example, in dimension 2, the equation

```
\(-\Delta u = (\partial_x^2 + \partial_y^2)u = f, \quad u|_{\partial \Omega} = 0\)
```