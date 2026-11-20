
one gets the regularized proper-time string propagator

```
W[\overline{X}_\mu(\overline{\sigma})] = \int_\varepsilon^\infty dA \exp \left\{ - \left( \frac{A/3}{2\pi \alpha'} \right) \left( \int_0^{(\pi \alpha') \frac{1}{2} t} \left( \frac{d\overline{X}_\mu(\overline{\sigma})}{d\overline{\sigma}} \right)^2 d\overline{\sigma} \right) - \left( \frac{1}{2\pi \alpha' A} \right) \left( \int_0^{(\pi \alpha') \frac{1}{2} t} (\overline{X}_\mu(\overline{\sigma}))^2 d\overline{\sigma} \right) \right\} \times \left( \det - \frac{D}{2} \left( -\Delta_{(\pi \alpha') \frac{1}{2} t A} \right) \right)
(1.59)
```

Just for completeness, we note the following exact expressions for the fluctuating world-sheet \( Z^a \) Laplacian determinant and its Green function on the rectangle \(\overbrace{0}^{(\pi \alpha') \frac{1}{2} t} \times \overbrace{0}^{A} s\):

```
\det \left[ -\Delta_{((\pi \alpha') \frac{1}{2} t, A)} \right] = \left( \prod_{n,m} \left[ \left( \frac{2\pi n}{(\pi \alpha') \frac{1}{2} t} \right)^2 + \left( \frac{2\pi m}{A} \right)^2 \right] \right)^{-D/2}
= \left( \frac{(\pi \alpha') \frac{1}{2} t}{A} \right)^{D/2} \exp \left( \frac{\pi}{6} \left( \frac{A}{(\pi \alpha') \frac{1}{2} t} \right) D \right) \times \left( \prod_{n=1}^\infty \left[ 1 - \exp \left( \frac{2\pi n A}{(\pi \alpha') \frac{1}{2} t} \right) \right]^{-2D} \right);
(1.60-a)
```

```
(-\Delta)^{-1}_{((\pi \alpha') \frac{1}{2} t, A)} (\overline{\sigma}, \overline{\sigma}', s, s')
= -\frac{1}{2} \left\{ \sum_{n,m=-\infty}^{+\infty} \left( \frac{e^{\frac{2 i \pi (n \overline{\sigma} - m \overline{\sigma}')}{(\pi \alpha') \frac{1}{2} t}}}{\left( \frac{2\pi n}{(\pi \alpha') \frac{1}{2} t} \right)^2 + \left( \frac{2\pi m}{A} \right)^2} \right) \right.
\left. \times \left[ \cos \left( \frac{2\pi m}{A} (s - s') \right) - \cos \left( \frac{2\pi m}{A} (s + s') \right) \right] \right\}
(1.60-b)
```

As a consequence we get for N-point Euclidean scalar meson Green function after disregarding the contribution of the functional determinant eq. (1.60-a) and by considering \(\sigma'^a = 1\) from now on

```
\tilde{G}_{(0)}(P_1^{ik}, \dots, P_N^{i_N k_N}) = -\frac{1}{2} \times \left\{ \int_{1/\Lambda_{QCD}}^\infty \frac{dt}{t} \int_0^t d\sigma_1 \dots \int_0^t d\sigma_N \left[ \int_\varepsilon^\infty dA \right. \right.
\left. \left. \times F \left( (P_k^\mu \cdot P_k^\mu), A, T; \{ \sigma_1, \dots, \sigma_N \} \right) \right] \right\}.
(1.61)
```

Where the quark-antiquark harmonic oscillator form factor coming from eqs. (1.59), eq. (1.54) (with for notation simplicity \(\pi\alpha' = 1\) and by considering the scalar case \(\frac{dX^{\mu_1}(\sigma_1)}{d\sigma} \dots \frac{dX^{\mu_N}(\sigma_N)}{d\sigma} \to 1\)) is given explicitly by the result:

```
\( F((P_k^\mu \tilde{P}_k^\mu), A, t, \{\sigma_1, \dots, \sigma_k\}) \)
\( = \left( \frac{(3+2A)\sqrt{\frac{2}{A}}}{6\pi \sinh(\sqrt{\frac{2}{A}} t)} \right)^{D/2} \times \exp \left\{ - \frac{3\sqrt{A}}{\sqrt{2}(3+2A) \sinh(\sqrt{\frac{2}{A}} t)} \right. \)
\( \times \left[ \sum_{k=1}^N (P_k^\mu \cdot \tilde{P}_k^\mu) \sinh \left( \sqrt{\frac{2}{A}} (t - \sigma_k) \right) \times \sinh \left( \sqrt{\frac{2}{A}} \right) \sigma_k \right] \right\} \quad (1.62)\)
```

It is very important to remark that our "toy model" given by eq. (1.62) has the correct structure to generate a Lorentz-invariant scattering amplitude, after continuation to Minkowski space, in light of the Hall and Wightman theorem [(9)] (\(2\pi\alpha' = 1\)). Namely:

```
\( G_{(\lambda QQ_D)}^\dots (P_1^{\mu_1} \dots P_N^{\mu_N}) = F_{(\lambda QQ_D)} (P_k^\mu \tilde{P}_k^\mu) \quad (1.63)\)
```

One point now worth to be called the reader attention for is that care should be taken in applying straightforwardly the Feynman path integral eq. (1.50) to represent the propagator of a particle possessing fermionic degrees in the presence of an external Gauge field [(3)]. One can avoid this operational path integral procedure by squaring the fermionic determinant and making use now of the well-defined proper-time formalism for bosonic coloured particles [(3)]. Namely (see eq. (1.51))

```
\( \det \ddagger (D(igA + J) D(igA + J)) \)
\( = \det \ddagger (D^\dagger (igA + J) D(igA + J)) \)
\( \times \det \left( \mathbf{1} - \frac{ig}{4} [\gamma^\mu, \gamma^\nu] (D^* D)^{-1} (igA + J) \times F_{\mu\nu} (igA + J) \right) \quad (1.64)\)
```

Since the Klein-Gordon bosonic propagator can be written in term of the \(SU(N)\) normalized holonomy factor as of as

```
\( (D^\dagger (igA_\mu + J_\mu) D (igA_\mu + J_\mu)) (x_1, x_2) \)
\( = N \left\{ \int_0^\infty dt \left. \frac{X(t)=x_2}{X(0)=x_1} D[X(\sigma)] e^{-\int_0^t \int_0^\sigma \dot{X}^2(\sigma) d\sigma} \right\} \right. \)
\( \times \psi_{x_1 x_2} [C, A] \times \Phi_{x_1 x_2} [C, J] \quad (1.65)\)
```

Here the non-abelian dynamical and abelian vectorial external sources phase factors are defined explicitly by

```
\(\psi_{x_1 x_2}[C, A] = \left[ \frac{1}{N} \mathbb{P} \left( \exp ig \oint_0^t A_\mu(X(\sigma)) dX^\mu(\sigma) \right) \right]\)

\(\Phi_{x_1 x_2}[C, J] = \left[ \exp \left( \oint_0^t J_\mu(X(\sigma)) dX^\mu(\sigma) \right) \right]\)

(1.66)
```

The final expression for the generating functional eq. (1.51) at large \(N\), is thus easily written in the proper-time formalism, before taking the Yang-Mills path integral average is

```
\(\ell g \left\{ \text{det}^{\frac{1}{2}} \left( D^\mu (igA + J) D (igA + J) \right) \right\}\)

\(= - \frac{1}{N} \left\{ \int_0^\infty \frac{dt}{t} \int d^4 x_1 \int d\mu [C_{x_1 x_2}] \right.\)

\(\left. (\text{Tr}_{SU(N)} \Psi_{x_1 x_2}[C, A]) \Phi_{x_1 x_2}[C, J] \right\}\)

\(- \left\{ \sum_{n=2}^\infty \left( \frac{1}{2} \right)^{n-1} \left( \frac{1}{1/N} \right)^n \right.\)

\(\left. \int d^4 x_1 \dots d^4 x_n \int_0^\infty (dt_1 \dots dt_n) \int d\mu [C_{x_1 x_2}] \right.\)

\(\left. d\mu [C_{x_n x_1}] \times \text{Tr}_{\text{Dirac}} [ (\gamma_{\mu_1} \gamma_{\nu_1}) \dots [ (\gamma_{\mu_n} \gamma_{\nu_n}) ] \right.\)

\(\left. \times \text{Tr}_{SU(N)} \left( \frac{\delta}{\delta \sigma_{\mu_1 \nu_1}(x_1)} (\psi_{x_1 x_2}[C, A] \Phi_{x_1 x_2}[C, A]) \right. \right.\)

\(\left. \left. \dots \dots \frac{\delta}{\delta \sigma_{\mu_n \nu_n}(x_n)} (\psi_{x_n x_1}[C, A] \Phi_{x_n x_1}[C, A]) \right) \right\} \right\}\)

(1.67)
```

Here the Migdal-Makeenko loop derivative is introduced ([3])

```
\(\frac{\delta}{\delta \sigma_{\mu\nu}(X(\overline{\sigma}))} = \lim_{\epsilon \to 0} \int_{-\epsilon}^{\epsilon} d\zeta \zeta \frac{\delta^2}{\delta X_\mu(\overline{\sigma} + \frac{\zeta}{2}) \delta X_\nu(\overline{\sigma} - \frac{\zeta}{2})}\)

(1.68)
```

which by its turn has the geometrical meaning of dividing the path trajectory \(C_{x_1 x_2}\), quite closely analogous to the joining and splitting picture of the old theory of dual strings (after taking the \(SU(\infty)\) limit into our constant gauge fields model as given by eq. (1.31) or eq. (1.35) in section 3 of this chapter).

Another point worth to call attention is the expansion parameter on eq. (1.67) is the color \(N\), but appearing now as a Laurent power series on

```
\(\left( \frac{1}{1/N} \right)^{+n} .\)
```

Conclusion: We can see from this work that another time in QCD physics it is raised hopes that on underlying string dynamics is in place to handle correctly the mathematical-calculational aspects of Euclidean Non-Abelian gauge–Abelian gauge theories in their confining phase, signaled here by a hypothesized non-vanishing energy for the non-perturbative vacuum ($|0\rangle tr(F^2)|0\rangle \neq 0$). (See eq. (1.27) for the analytic expression of this hypothesis)

At this point let us remark that our string representation for the QCD-Eguchi-Kawai reduced model is a free bosonic one. However if one considers next non-constant full space-time variable corrections/fluctuations to the gauge connections entering into the full Yang-Mills path integrals, one is led to the self-avoiding fermionic full structure of the $QCD(SU(\infty))$ ([3]) with the extrinsic string as an effective bosonic string representation for $QCD(SU(\infty))$ (chapter 3).

Finally, we should roughly say that our path integral is at $SU(\infty)$, but surely we are in the context of a somewhat $\frac{1}{D}$ expansion for the pure quantum Yang-Mills field, with a non-perturbative vacuum. Unfortunately, the famous $\frac{1}{D}$ expansion of Lattice QCD has not been generalized or even well-understood on the continuum. We hope that our work should be a step in this direction.

## 1.5 Appendix A

Let us consider the term

```
$J_1 = \exp \left\{ \frac{1}{4} G_0^a G_0^b G_0^c G_0^d \mathcal{L}_{abcd} \times \left[ g^2 V + \frac{(g^2 S)^2}{(N/2)} \right] \right\}$ (A.1)
```

After the re-scaling

```
$G'_{0,i} = \tilde{G}'_{0,i} \left[ g^2 V + \frac{(g^2 S)^2}{(N/2)} \right]^{-\frac{1}{4}}$ (A.2)
```

It turns out to be

```
$I_1 = \exp \left\{ \frac{1}{4} \tilde{G}_0^a \tilde{G}_0^b \tilde{G}_0^c \tilde{G}_0^d \mathcal{L}_{abcd} \right\}$ (A.3)
```

However a "mixed" term of the form

```
$I_2 = \exp \left\{ \frac{1}{4} G_0^a G_0^b G_0^c G_0^d \mathcal{L}_{abcd} (g^2 V) \right\}$ (A.4)
```

under the re-scaling

```
$G'_{2f} = \tilde{G}'_{2f} [g^2 V]^{-\frac{1}{4}}$ (A.5)
```
