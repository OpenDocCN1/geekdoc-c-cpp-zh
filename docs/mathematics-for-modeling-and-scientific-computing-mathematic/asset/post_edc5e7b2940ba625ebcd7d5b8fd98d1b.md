
As mentioned above, \(\mathcal{A}_k\) is symmetric positive definite, whereas \(\mathcal{B}_k \mathcal{B}_k^T\) is symmetric and positive: for all \(\xi \in \mathbb{R}^{2J+1} \setminus \{0\}\), we have \(\mathcal{A}_k \xi \cdot \xi \ge \lambda_m |\xi|^2\) and \(\mathcal{B}_k \mathcal{B}_k^T \xi \cdot \xi \ge 0\). It follows that the sequence \((\mathcal{W}_k)_{k \ge 0}\) is bounded: \(\|\mathcal{W}_k\| \le \frac{\|\mathcal{F}^{(J)}\|}{\lambda_m}\). We can extract a convergent subsequence: \(\lim_{k \to \infty} \mathcal{W}_{\varepsilon_k} = \mathcal{W}\). Passing to the limit in (2.56), we obtain

\(\varepsilon_k(\mathcal{A}_k U_{\varepsilon_k} - \mathcal{F}^{(J)}) + \mathcal{B}_k \mathcal{B}_k^T U_{\varepsilon_k} = 0 \xrightarrow{k \to \infty} \mathcal{B}_k \mathcal{B}_k^T U = 0\)

so \(U \in \text{Ker}(\mathcal{B}_k \mathcal{B}_k^T)\). Now, \(\mathcal{B}_k \mathcal{B}_k^T U \cdot U = \mathcal{B}_k^T U \cdot \mathcal{B}_k^T U = \|\mathcal{B}_k^T U\|^2\), so \(U \in \text{Ker}(\mathcal{B}_k^T)\): the limit satisfies the desired incompressibility constraint. Let \(\mathcal{Y} \in \mathbb{R}^{2J+1}\), such that \(\mathcal{B}_k^T \mathcal{Y} = 0\). We have

\(0 = (\mathcal{A}_k U_{\varepsilon_k} + \frac{1}{\varepsilon_k} \mathcal{B}_k \mathcal{B}_k^T U_{\varepsilon_k} - \mathcal{F}^{(J)}) \cdot \mathcal{Y} = 0 + (\mathcal{A}_k U_{\varepsilon_k} - \mathcal{F}^{(J)}) \cdot \mathcal{Y} \xrightarrow{k \to \infty} (\mathcal{A}_k U - \mathcal{F}^{(J)}) \cdot \mathcal{Y} = 0.\)

The limit \(\mathcal{Y}\) is therefore such that \((\mathcal{A}_k U - \mathcal{F}^{(J)}) \in \text{Ker}(\mathcal{B}_k^T)^\perp = \text{Ran}(\mathcal{B}_k)\). Since we have shown that the system \(\mathcal{A}_k U + \mathcal{B}_k P = \mathcal{F}^{(J)}\), \(\mathcal{B}_k^T U = 0\) has a unique solution, it follows that the entire sequence \((\mathcal{W}_k)_{k \ge 0}\) converges.

In practice, this kind of method, which can nevertheless be efficient, leads to two types of difficulties, both related to the fact that they depend on a parameter \(\varepsilon > 0\). On the one hand, the role of the penalization parameter is not easy to analyze with respect to the discretization parameters. On the other hand, we can see that the matrix

\(\mathcal{A}_\varepsilon = \mathcal{A}_k + \frac{1}{\varepsilon} \mathcal{B}_k \mathcal{B}_k^T\)

of the underlying system is ill conditioned. Indeed, the matrix \(\mathcal{A}_\varepsilon\) is symmetric positive definite and its conditioning is given by the ratio of the extreme eigenvalues. The largest eigenvalue of \(\mathcal{A}_\varepsilon\) is given by

\(\Lambda_\varepsilon = \max_{\mathcal{Y} \neq 0} \frac{\mathcal{A}_\varepsilon \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} \ge \frac{1}{\varepsilon} \max_{\mathcal{Y} \neq 0} \frac{\mathcal{B}_k \mathcal{B}_k^T \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} = \frac{\mu}{\varepsilon}\)

where \(\mu\) is the largest eigenvalue of the symmetric matrix \(\mathcal{B}_k \mathcal{B}_k^T\). However, we note also that for all \(\mathcal{Y} \neq 0\), such that \(\mathcal{B}_k^T \mathcal{Y} = 0\), we have

\(\frac{\mathcal{A}_\varepsilon \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} = \frac{\mathcal{A}_k \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} \le \max_{\mathcal{Y} \neq 0, \mathcal{B}_k^T \mathcal{Y} = 0} \frac{\mathcal{A}_k \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} = \sigma.\)

It follows that the smallest eigenvalue of \(\mathcal{A}_\varepsilon\) satisfies

\[
\lambda_\varepsilon = \min_{\mathcal{Y} \neq 0} \frac{\mathcal{A}_\varepsilon \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} \le \min_{\mathcal{Y} \neq 0, \mathcal{B}_k^T \mathcal{Y} = 0} \frac{\mathcal{A}_\varepsilon \mathcal{Y} \cdot \mathcal{Y}}{\|\mathcal{Y}\|^2} \le \sigma.
\]

It follows that

\[
\text{cond}(\mathcal{A}_\varepsilon) = \frac{\Lambda_\varepsilon}{\lambda_\varepsilon} \ge \frac{\mu}{\varepsilon \sigma}.
\]

In order to appropriately approximate the constraint, we must take small values of \(\varepsilon\); however, the conditioning of the linear system that determines the approximate solution \(\mathcal{W}_\varepsilon\) is degraded. This difficulty is illustrated in Figure 2.48.

We test these methods numerically, in the case where \(0 < x < 2\) and \(k = 3\). The applied force is given by

\[
f(x) = 2 \sin(x), \quad g(x) = \cos(3x + 0.08).
\]

Figure 2.41 is obtained by directly solving the linear system. Given the conditions of this simulation (200 discretization points), conditioning is of the order of \(8 \cdot 10^4\). Figures 2.42-2.44 show the velocity field \((U(x,y), V(x,y))\) and pressure \(P(x,y)\) fields. Figure 2.45 shows the velocity field; we clearly see the formation of "vortices" that turn in opposite directions (for this figure, \(k = 3\); the number of structures clearly depends on the parameter \(k\)). We obtain similar curves using the Arrow-Hurwicz algorithm, with, for example, the parameters \(\varrho = 3 \cdot 10^{-5}\) and \(\alpha = 1.1/\varrho\). Note that \(\varrho\) must be chosen small enough to ensure convergence; if we seek to perform simulations with larger parameters, the calculation is unstable and can lead to outlying values. This phenomenon is explained by the fact that condition [2.51] becomes more constraining when the grid is finer, as is shown by the evolution of the norm of \(\mathcal{A}_\varepsilon\) in Figure 2.46. With these parameters, we obtain a solution such that the relative error \(\frac{\|\mathcal{A}_\varepsilon \mathcal{W}_{n+1} - \mathcal{B}_k \mathcal{P}_n\|}{\|\mathcal{A}_\varepsilon \mathcal{W}_{n+1}\|}\) and the norm of the discrete divergence \(\|\mathcal{B}_k \mathcal{W}_{n+1}\|\) are less than \(10^{-5}\), within approximately 33000 iterations. With the same stopping criteria, the Uzawa algorithm provides the result in 18 iterations for \(\varrho = 1.1\). Therefore, even if it is necessary to solve linear systems at each iteration, this algorithm is faster. Figure 2.47 shows the velocity fields obtained using the penalization method with \(\varepsilon = (10^{-2})^k\), and \(k\) varying from 1 to 6. Figure 2.48 shows the degradation of the conditioning when \(\varepsilon \to 0\), while the incompressibility condition is better satisfied. This discussion clearly shows that the choice of the numerical method and the evaluation of its practical efficiency rely on subtle arguments.

![](img/37e215dcb7e89ca3a6f4fef860ad1174_276_0.png)

Figure 2.41. Simulation of Stokes problem (200 discretization points). For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_276_1.png)

Figure 2.42. Simulation of Stokes problem (200 discretization points): horizontal component of the velocity field. For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_277_0.png)

Figure 2.43. Simulation of Stokes problem (200 discretization points): vertical component of the velocity field. For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_277_1.png)

Figure 2.44. Simulation of Stokes problem (200 discretization points): pressure field. For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_278_0.png)

Figure 2.45. Simulation of Stokes problem: velocity field (k = 1)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_278_1.png)

Figure 2.46. Evolution of the norm of $\omega_h$, as a function of the number of discretization points J. For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_279_0.png)

Figure 2.47. Velocity fields using the penalization method for different values of $\varepsilon$. For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_279_1.png)

Figure 2.48. Conditioning of the penalized linear system and divergence of the velocity field as a function of $\varepsilon$.
