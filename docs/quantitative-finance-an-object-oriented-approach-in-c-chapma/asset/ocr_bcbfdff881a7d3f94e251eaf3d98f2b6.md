case can the scheme be considered stable. To answer this question, Seydel (2006) provides two useful lemmas from linear algebra.$^5$

# **Lemma 5.1** Define \(\rho(A)\) as the spectral radius of the \(M \times M\) matrix \(A\),

\(\rho(A) := \max_i |\lambda_i^A|\)

where \(\lambda_1^A, \dots, \lambda_M^A\) are the eigenvalues of \(A\). Then

\(\rho(A) < 1 \Leftrightarrow A^k z \to 0 \text{ for all } z \text{ and } k \to \infty \Leftrightarrow \lim_{k \to \infty} \{(A^k)_{ji}\} = 0\)

Therefore the error in (5.10) is damped if the largest absolute eigenvalue of \(A\) is less than 1. In order to derive a sufficient condition on \(\Delta x\) to ensure this, we use

# **Lemma 5.2** Let \(G = \begin{pmatrix} \alpha & \beta & 0 \\ \gamma & \ddots & \ddots & 0 \\ \vdots & \ddots & \ddots & \beta \\ 0 & & \gamma & \alpha \end{pmatrix}\) be an \(M \times M\) matrix.

The eigenvalues \(\lambda_j^G\) and the eigenvectors \(v^{(j)}\) of \(G\) are

\(\lambda_j^G = \alpha + 2\beta \sqrt{\frac{\gamma}{\beta}} \cos \frac{j\pi}{M+1}, \quad j=1, \dots, M\)

\(v^{(j)} = \left( \sqrt{\frac{\gamma}{\beta}} \sin \frac{j\pi}{M+1}, \left( \sqrt{\frac{\gamma}{\beta}} \right)^2 \sin \frac{2j\pi}{M+1} \dots \left( \sqrt{\frac{\gamma}{\beta}} \right)^M \sin \frac{Mj\pi}{M+1} \right)\)

Thus the error is damped if

\(\left| p_m + 2p_u \sqrt{\frac{p_d}{p_u}} \cos \frac{j\pi}{M+1} \right| < 1 \quad \forall 1 \le k \le M \Leftrightarrow |p_m + 2\sqrt{p_d p_u}| < 1 \quad \forall 1 \le k \le M\)

Inserting (5.7), this becomes

\(\left| 1 - \Delta t \frac{\sigma^2}{\Delta x^2} \pm \Delta t \left( \frac{ \left( \frac{\sigma^2}{\Delta x^2} \right)^2 - \frac{\nu^2}{\Delta x^2} }{\Delta x^2} \right) \right| < 1 \Leftrightarrow \begin{cases} \sqrt{ \left( \frac{\sigma^2}{\Delta x^2} \right)^2 - \frac{\nu^2}{\Delta x^2} } < \frac{\sigma^2}{\Delta x^2} \\ \Delta t \sqrt{ \left( \frac{\sigma^2}{\Delta x^2} \right)^2 - \frac{\nu^2}{\Delta x^2} } < 2 - \Delta t \frac{\sigma^2}{\Delta x^2} \end{cases}\)