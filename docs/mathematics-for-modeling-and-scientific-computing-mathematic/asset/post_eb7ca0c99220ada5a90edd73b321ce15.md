
operators: for $u : \Omega \subset \mathbb{R}^N \to \mathbb{R}^N$ a vector-valued function, such that $u|_{\partial \Omega} = 0$, and $p : \Omega \to \mathbb{R}$ a scalar function, we have (with the appropriate regularity assumptions)

$$\int_{\Omega} \nabla p \cdot u \, \mathrm{d}X = - \int_{\Omega} p \, \mathrm{div}(u) \, \mathrm{d}X.$$

Here, in dimension $N = 2$ ($X = (x, y)$), the gradient operator

$$\nabla : p \mapsto \begin{pmatrix} \partial_x p \\ \partial_y p \end{pmatrix}$$

is replaced by the operator

$$\mathscr{P} : p \mapsto \begin{pmatrix} \partial_x p \\ kp \end{pmatrix}$$

and the duality relation becomes

$$\int_0^L \mathscr{P} p \cdot u \, \mathrm{d}x = - \int_0^L p \, \mathscr{P}^* u \, \mathrm{d}x,$$

with

$$\mathscr{P}^* : u = \begin{pmatrix} u_1 \\ u_2 \end{pmatrix} = \partial_x u_1 - k u_2,$$

which plays the role of the operator $\mathrm{div}(u) = \partial_x u_1 + \partial_y u_2$. It is necessary to understand lemma 2.10 as a decomposition $u = \mathscr{P} p + \Phi$, with $\mathscr{P}^* \Phi = 0$, which is of the form $\mathrm{Ran}(\mathscr{P}) \oplus \mathrm{Ker}(\mathscr{P}^*)$. The multidimensional analogue is obtained by writing $u = \nabla p + \Phi$, with $\Phi$ a vector function satisfying $\mathrm{div}(\Phi) = 0$. It is important to keep these remarks in mind to properly understand the arguments presented here.

This statement is important and has several applications in multidimensional versions. Here, it is not entirely sufficient for identifying the vector $(W, Z)$ in [2.42]. Indeed, if we assume that this vector is an element of $L^2([0, L])$ (which is not the case in general), we can decompose $(W, Z) = (\frac{\mathrm{d}}{\mathrm{d}x} p + R, kp + S)$ and obtain $\int_0^L (W, Z) \cdot (\phi, \psi) \, \mathrm{d}x = \int_0^L (R, S) \cdot (\phi, \psi) \, \mathrm{d}x = 0$ for all $(\phi, \psi) \in H^1_{0,1}$, in addition to $\int_0^L (R \frac{\mathrm{d}}{\mathrm{d}x} \phi + S k \phi) \, \mathrm{d}x = 0$ for all $\phi \in H^1([0, L])$. However, this does not allow us to conclude that $R = S = 0$. Thus we require more sophisticated functional tools.

### Step 1

We begin by introducing $H^{-1}([0, L])$, the dual space of $H^1_0([0, L])$. It is the set of continuous linear forms on $H^1_0([0, L])$: a linear form $\ell$ on $H^1_0([0, L])$ is an element of \( H^{-1}(0, L) \) when there exists a \( C > 0 \), such that for all \( u \in H_0^1(0, L) \), we have

\( |\ell(u)| \le C \|u\|_{H^1}, \quad \text{where } \|u\|_{H^1}^2 = \int_0^L \left( |u(x)|^2 + \left| \frac{d}{dx} u(x) \right|^2 \right) dx \).

We can then write

\( \|\ell\|_{H^{-1}} = \sup_{u \in H_0^1(0, L)} \frac{|\ell(u)|}{\|u\|_{H^1}} \).

A key example is given in the following lemma, whose proof is a direct consequence of the Cauchy-Schwarz inequality.

### LEMMA 2.11

Let \( p \in L^2(0, L) \). We associate it with the linear form denoted as \( \frac{dp}{dx} \) and defined by

for any \( \varphi \in H_0^1(0, L) \), \( \frac{dp}{dx}(\varphi) = - \int_0^L p(x) \frac{d}{dx} \varphi(x) \, dx \).

Then, \( \frac{dp}{dx} \in H^{-1}(0, L) \) with \( \|\frac{dp}{dx}\|_{H^{-1}} \le \|p\|_{L^2} \).

### Step 2

Using the same reasoning, we can define the derivative \( \frac{d\ell}{dx} \) of a linear form \( \ell \) of \( H^{-1}(0, L) \) by writing

for any \( \varphi \in C_c^\infty(0, L) \), \( \frac{d\ell}{dx}(\varphi) = -\ell \left( \frac{d\varphi}{dx} \right) \).

We thus consider the following subspace:

\( \mathscr{X} = \left\{ \ell \in H^{-1}(0, L), \quad \frac{d\ell}{dx} \in H^{-1}(0, L) \right\} \).

If we let \( \ell \in \mathscr{X} \), it therefore implies that there exists a \( C > 0 \), such that for all \( \varphi \in C_c^\infty(0, L) \), we have

\( \left| \frac{d\ell}{dx}(\varphi) \right| \le C \|\varphi\|_{H^1} \). [2.44]

(note that for the elements of \( H^{-1} \), the estimate would additionally involve the norm of the second derivative of \( \varphi \) in \( L^2 \)).

### LEMMA 2.12

We have \(\mathscr{X} = L^2(]0, L[)\). Moreover, there exists two constants \(\underline{c}, \overline{c} > 0\), such that the equivalence of norms

\[
\underline{c}\|p\|_{L^2} \le \|p\|_{\mathscr{X}} := \|p\|_{H^{-1}} + \|\frac{dp}{dx}\|_{H^{-1}} \le \overline{c}\|p\|_{L^2}
\]

is satisfied for all \(p \in L^2(]0, L[)\).

### PROOF

Lemma 2.11 ensures the inclusion \(L^2(]0, L[) \subset \mathscr{X}\) since it is clear that \(L^2(]0, L[) \subset H^{-1}(]0, L[)\). In particular, note that \(\|p\|_{\mathscr{X}} \le 2\|p\|_{L^2}\). The difficulty is in proving the inverse inclusion. Let \(\psi \in C_c^\infty(]0, L[)\). We fix a \(C^\infty\) function \(\theta\) on \(]0, L[\), such that

- 0 \le \theta(x) \le 1, \quad \text{for } x \in ]0, L[,
- \theta(x) = 1, \quad \text{for } x \in [3L/4, L],
- \theta(x) = 0, \quad \text{for } x \in ]0, L/4].

![](img/37e215dcb7e89ca3a6f4fef860ad1174_258_0.png)

Figure 2.39. Function \(x \mapsto \theta(x)\)

Finally, we set

\[
\varphi(x) = \int_0^x \psi(y) \, dy - \theta(x) \int_0^L \psi(y) \, dy.
\]

This function is still \( C^\infty \) and its support is included in the open set \( ]0, L[ \). Then, for \( \ell \in \mathscr{X} \), we have

\[
\ell(\psi) = \ell \left( \frac{d}{dx} \varphi + \int_0^L \psi(y) dy \times \frac{d}{dx} \theta \right)
= \ell \left( \frac{d}{dx} \varphi \right) + \int_0^L \psi(y) dy \times \ell \left( \frac{d}{dx} \theta \right).
\]

Since \( \ell \in \mathscr{X} \), we have

\[
\left| \frac{d\ell}{dx}(\varphi) \right| \le \|\ell\|_{\mathscr{X}} \|\varphi\|_{H^1}.
\]

Furthermore, the Cauchy-Schwarz inequality makes it possible to dominate \( \int_0^L |\psi(y) dy| \le \sqrt{L} \|\psi\|_{L^2} \). It follows that

\[
\|\varphi\|_{H^1} \le \|\psi\|_{L^2} \sqrt{2(1+L^2+L\|\theta\|_{H^1})}.
\]

We let \( m_1 \) denote the constant, which is dependent on \( L \) and \( \theta \), involved in this estimate. Finally, \( \frac{d\theta}{dx} \in C^\infty(]0, L[) \), so that \( \ell(\frac{d}{dx} \theta) \) is well defined and dominated by \( \|\ell\|_{H^{-1}} \|\frac{d\theta}{dx}\|_{H^1} \le \|\ell\|_{\mathscr{X}} \|\frac{d\theta}{dx}\|_{H^1} \), we denote the right hand side as \( \|\ell\|_{\mathscr{X}} m_2 \). We thus obtain

\[
|\ell(\psi)| = \left| \ell \left( \frac{d}{dx} \varphi \right) + \int_0^L \psi(y) dy \times \ell \left( \frac{d}{dx} \theta \right) \right| \le \|\psi\|_{L^2} \|\ell\|_{\mathscr{X}} (m_1 + \sqrt{L}m_2).
\]

Then, \( \ell \) is extended as a continuous linear form on \( L^2(]0, L[) \), and by the Riesz theorem (theorem 4.37 in [GOU 11]), we can identify it to a function \( p \in L^2(]0, L[) \) :

\[
\ell(\psi) = \int_0^L p(x) \psi(x) dx.
\]

### NOTE 2.10

Lemma 2.12 can be adapted to higher dimensions where it is known as “Necas’s lemma” (NEC 96). In the whole space (respectively in a periodic domain), it can be proved directly by using the Fourier transform (respectively Fourier series). Recall that \( \widehat{\nabla \varphi}(\xi) = i\xi \hat{\varphi}(\xi) \) and therefore

\[
\|\phi\|_{H^1}^2 = \frac{1}{(2\pi)^N} \int (1+\xi^2)|\hat{\phi}(\xi)|^2 d\xi.
\]

This allows us to define the dual norm

\[
\|\ell\|_{H^{-1}} = \frac{1}{(2\pi)^N} \int \frac{|\hat{\ell}(\xi)|^2}{1+\xi^2} d\xi.
\]

We thus write

\[
|\tilde{p}(\xi)|^2 = \frac{|\tilde{p}(\xi)|^2}{1+\xi^2} + \frac{\xi^2|\tilde{p}(\xi)|^2}{1+\xi^2} = \frac{|\tilde{p}(\xi)|^2}{1+\xi^2} + \frac{|\widehat{\nabla p}(\xi)|^2}{1+\xi^2}.
\]

By integrating and using the Plancherel (theorem 6.11 in [GOU 11]), we find

\[
\underbrace{\int |\tilde{p}(\xi)|^2 d\xi}_{(2\pi)^N \|p\|_{L^2}^2} = \underbrace{\int \frac{|\tilde{p}(\xi)|^2}{1+\xi^2} d\xi}_{(2\pi)^N \|p\|_{\dot{H}^{-1}}^2} + \underbrace{\int \frac{|\widehat{\nabla p}(\xi)|^2}{1+\xi^2} d\xi}_{(2\pi)^N \|\nabla p\|_{\dot{H}^{-1}}^2}.
\]

The proof of this statement on a domain \(\Omega\) is somewhat technical (see, for example, section 1, Chapter IV in [BOY 06]).

### Step 3

We now move on to vector-valued objects. We seek to identify

\[
\mathscr{Y} = \left\{ \begin{pmatrix} \frac{d\phi}{dx} \\ kp \end{pmatrix}, p \in L^2([0, L]) \right\} \subset H^{-1}([0, L]),
\]

with

\[
(H_{0,k}^1)^\perp = \left\{ \begin{pmatrix} U \\ V \end{pmatrix} \in H^{-1}([0, L]), U(\phi) + V(\psi) = 0, \text{ for any } \begin{pmatrix} \phi \\ \psi \end{pmatrix} \in H_0^1([0, L]) \text{ such that } \frac{d\phi}{dx} - k\psi = 0 \right\}.
\]

We know that

\(\mathscr{Y} \subset (H_{0,k}^1)^\perp,\)

since for all \(p \in L^2([0, L])\) and all \((\phi, \psi) \in H_{0,k}^1\), we have

\[
\frac{dp}{dx}(\phi) + kp(\psi) = -\int_0^L p(x) \left( \frac{d\phi}{dx} - k\psi \right) dx = 0.
\]

Suppose it is proved that

\(\mathscr{Y} \text{ is a closed subspace of } H^{-1}.\)
