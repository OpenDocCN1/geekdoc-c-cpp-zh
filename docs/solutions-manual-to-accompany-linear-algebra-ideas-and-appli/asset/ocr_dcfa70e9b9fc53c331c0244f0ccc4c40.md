We compute

$Q^{-1} = \frac{1}{2} \begin{bmatrix} 0 & 1 & 0 \\ -4 & -2 & 2 \\ 2 & 1 & 0 \end{bmatrix}$

Hence,

$A^k = QD^k Q^{-1} = \frac{1}{2} \begin{bmatrix} 2(3^k) & -1 + 3^k & 0 \\ 0 & 0 & 0 \\ -4 + 4(3^k) & -2 + 2(3^k) & 2 \end{bmatrix}$

Before ending this section, we should make one final comment concerning bases of eigenvectors. Notice that in all the examples we never bothered to show that our sets of eigenvectors were linearly independent. This is because sets formed from eigenvectors corresponding to different eigenvalues are always linearly independent due to the following theorem.

**Theorem 5.5** Let \(A\) be an \(n \times n\) matrix and let \(Q_1, Q_2, \dots, Q_k\) be eigenvectors for \(A\) corresponding to the eigenvalues \(\lambda_i\). Suppose that the \(\lambda_i\) are all different. Then \(\{Q_1, Q_2, \dots, Q_k\}\) is a linearly independent subset of \(\mathbb{R}^n\).

**Proof.** Suppose that \(\{Q_1, Q_2, \dots, Q_k\}\) is a linearly dependent set. Then there is some smallest number \(j\) such that \(S = \{Q_1, Q_2, \dots, Q_j\}\) is linearly dependent. Of course, \(j > 1\) since \(Q_1 \neq \mathbf{0}\). Consider the dependency equation

$c_1 Q_1 + c_2 Q_2 + \dots + c_j Q_j = \mathbf{0}$

We multiply both sides of this equation by \(A\), producing

$$\begin{aligned} \mathbf{0} &= c_1 A Q_1 + c_2 A Q_2 + \dots + c_j A Q_j \\ &= \lambda_1 c_1 Q_1 + \lambda_2 c_2 Q_2 + \dots + \lambda_j c_j Q_j \end{aligned}$$

We now multiply both sides of formula (5.12) above by \(\lambda_j\) and subtract it from formula (5.13). Notice that \(Q_j\) drops out. We get

$$\mathbf{0} = (\lambda_1 - \lambda_j)c_1 Q_1 + (\lambda_2 - \lambda_j)c_2 Q_2 + \dots + (\lambda_{j-1} - \lambda_j)c_{j-1} Q_{j-1}$$

From the choice of \(j\), \(\{Q_1, \dots, Q_{j-1}\}\) is linearly independent. Furthermore \(\lambda_i - \lambda_j \neq 0\) for \(i < j\). It follows that \(c_i = 0\) for \(1 \le i < j\). Then formula (5.12) shows that \(c_j = 0\) as well. This contradicts the fact that \(S\) is linearly dependent, proving the theorem.