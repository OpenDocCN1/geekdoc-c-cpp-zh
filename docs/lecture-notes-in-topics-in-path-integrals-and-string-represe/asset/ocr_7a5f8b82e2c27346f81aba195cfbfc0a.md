where we have suppressed the $O(2)$ indices and consider the fermionic fields as complex fields. The average $\langle \rangle$ is defined as in Ref. 8 or chapter 2, but with the appropriate boundary conditions of Refs. 10-13 and $J_R(x)$ ($R=1, ..., N$) is an external source with $O(N)$ indices.

Before turning to the computation of the $N$-point off-shell amplitudes it is instructive to remark that Eq. (5.3) is the string generalization of the analogous formulas in an $SO(N)$ quantum particle dynamics:

```
\begin{align*}
\Gamma[J_R(x)] &= \int_{\varphi_i(0)=\varphi_i(T)} d[e(\zeta)] d[\varphi_p(\zeta)] d[\theta_i(\zeta)] e^{-I[J_R(x)]}, \\
I[J_R(x)] &= m \int_0^T d\zeta \left( e(\zeta) \dot{\varphi}_p \mu^2(\zeta) + \frac{1}{e(\zeta)} \right) + i \int_0^T \theta_i(\zeta) \dot{\theta}_i(\zeta) d\zeta \\
&+ \int_0^T d\zeta e(\zeta) J_R[\varphi_p(\zeta)] [\theta_i(\zeta) (\lambda_R)_{ij} \theta_j(\zeta)].
\end{align*}
```

In a gauge $e(\zeta) = \text{const}$, we find that $\lim_{J_R(x) \to 0} \delta^2 \Gamma[J_R(x)] / \delta J_{R_1}(x_1) \delta J_{R_2}(x_2)$ is the quantum-mechanical propagator of a free $SO(N)$ bosonic particle.

Let us now pass on to the problem of evaluating the scalar $N$-point off-shell scattering amplitude through the correlation functions of the associated effective quantum Liouville theory for the case of $\mathcal{D}$ being the upper half-plane $R_+^2 = \{(\xi_1, \xi_2) | \xi_2 \ge 0\}$. In momentum space, it is given by

```
\hat{A}_{R_1, ..., R_N}(p_1, ..., p_N) = \left\langle \int_{R_+^2} \prod_{j=1}^N d^2\xi_j^{(H)} e(\xi_j) \exp \left[ i(p_j^{(A)} \cdot \phi^{(A)}(\xi_j)) \right] [\psi^i(\xi_j) (\lambda_R)_{ij} \mu \psi^j(\xi_j)] \right\rangle,
```

where $(;)$ means the Euclidean scalar product over the Lorentz indices and

```
\prod_{j=1}^N d^2\xi_j^{(H)} = \prod_{j=1}^N \prod_{a \neq b \neq c \neq d} d^2\xi_j |\xi_a - \xi_a|^2 |\xi_c - \xi_b|^2
```

is the Mbius-invariant Haar measure which takes into account the (physical) residual symmetry of the projective group not fixed by the conformal gauge.

The physical spectrum is determined by considering the poles of the expression $\hat{A}_{R_1} ... \hat{R}_N(p_1, ..., p_N)$ and the associated residues identified with the on-shell scattering amplitudes for the related string excitation.

Proceeding as in Refs. 10-13 by introducing the family $\mathcal{L}_j = e^{-2(j+1)(A(Z,Z') \partial_{Z'} + \partial_Z A(Z,Z'))} \partial_Z$ of self-adjoint operators acting on an appropriate space of two-component real functions on $R_+^2 = \{Z = \xi_1 + i\xi_2; \xi_2 \ge 0\}$