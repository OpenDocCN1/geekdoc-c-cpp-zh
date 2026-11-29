
# Chapter 3
## Removable singularities

We will study removable singularities for the Cauchy-Riemann, Laplace, and minimal surface equations. As these equations are in the divergence form $\mathrm{div}[\phi\langle Du\rangle]=0$, the integration by parts theorem established in the previous chapter is a natural tool. We define removable sets by means of Hausdorff measures, mostly without any topological restrictions. The results are established by short and simple arguments, which rely on the relationship between weak and strong solutions of partial differential equations. A few basic facts about distributions and weak solutions are stated without proofs. We made no attempt to survey the long history concerning removable singularities.

### 3.1. Distributions

A *multi-index* is an $n$-tuple $\alpha := (\alpha_1, \dots, \alpha_n)$ where $\alpha_i$ are nonnegative integers. Let $|\alpha| := \sum_{i=1}^{n} \alpha_i$ and

$$D^{\alpha} := D_1^{\alpha_1} \cdots D_n^{\alpha_n} = \left( \frac{\partial}{\partial \xi_1} \right)^{\alpha_1} \cdots \left( \frac{\partial}{\partial \xi_n} \right)^{\alpha_n}.$$

Note that if $|\alpha|=0$, then $D^{\alpha}f = f$ for any $f : \mathbb{R}^n \to \mathbb{C}$.

Let $\Omega \subset \mathbb{R}^n$ be an open set. Employing convention (1.1.2), we say that a sequence $\{\varphi_i\}$ in $C_c^{\infty}(\Omega; \mathbb{C})$ *converges to zero in the sense of test functions* if the following conditions hold:

- (i) $\{\varphi_i\}$ is a sequence in $C_c^{\infty}(U;\mathbb{C})$ for an open set $U \Subset \Omega;$
- (ii) $\lim |D^{\alpha} \varphi_i||_{L^{\infty}(\Omega;\mathbb{C})} = 0$ for each multi-index $\alpha$.

The complex linear space $C_c^{\infty}(\Omega;\mathbb{C})$ equipped with this convergence is denoted by $\mathcal{D}(\Omega;\mathbb{C})$, and the elements of $\mathcal{D}(\Omega;\mathbb{C})$ are called *test functions*. The real linear subspace of $\mathcal{D}(\Omega;\mathbb{C})$ consisting of all real-valued test functions is denoted by $\mathcal{D}(\Omega)$. 

A *distribution* is a linear functional $L: \mathcal{D}(\Omega;\mathbb{C}) \to \mathbb{C}$ such that

$$\lim L(\varphi_i)=0$$

for each sequence $\{\varphi_i\}$ in $\mathcal{D}(\Omega; \mathbb{C})$ that converges to zero in the sense of test functions. The complex linear space of all distributions is denoted by $\mathcal{D}'(\Omega; \mathbb{C})$. The real linear space $\mathcal{D}'(\Omega)$ is defined analogously.

**Remark 3.1.1.** In Example 3.6.5 below we define a locally convex topology $\mathcal{S}$ in the spaces $\mathcal{D}(\Omega)$ of real-valued test functions so that the space $\mathcal{D}'(\Omega)$ of distributions is the dual space of $(\mathcal{D}(\Omega), \mathcal{S})$. The reader familiar with complex locally convex spaces will recognize instantly that a similar topology can be defined in the space $\mathcal{D}(\Omega; \mathbb{C})$ of complex-valued test functions [64, Section 6.2].

**Example 3.1.2.** Let $f \in L^1_{loc}(\Omega; \mathbb{C})$, let $\mu$ be a Radon measure in $\Omega$, and let $v \in L^1_{loc}(\Omega; \mathbb{R}^n)$. The linear functionals

$L_f : \varphi \mapsto \int_\Omega f \varphi dx : \mathcal{D}(\Omega; \mathbb{C}) \to \mathbb{C},$ (1)

$L_\mu : \varphi \mapsto \int_\Omega \varphi d\mu : \mathcal{D}(\Omega; \mathbb{C}) \to \mathbb{C},$ (2)

$F_v : \varphi \mapsto -\int_\Omega v \cdot D\varphi dx : \mathcal{D}(\Omega) \to \mathbb{R}$ (3)

are examples of distributions. Distribution $F_v$ is called the distributional divergence of $v$, since if $v \in C^1(\Omega; \mathbb{R}^n)$ integration by parts yields

$F_v(\varphi) = \int_\Omega \varphi \div v dx = L_{\div v}(\varphi)$

for each test function $\varphi \in \mathcal{D}(\Omega)$.

Let $\alpha$ be a multi-index. If $f \in C^{|\alpha|}(\Omega; \mathbb{C})$, then repeated applications of the integration by parts theorem yield

$\langle L_{D^\alpha f}, \varphi \rangle = \int_\Omega \varphi(x) D^\alpha f(x) dx$
$= (-1)^{|\alpha|} \int_\Omega f(x) D^\alpha \varphi(x) dx = (-1)^{|\alpha|} \langle L_f, D^\alpha \varphi \rangle$

for each $\varphi \in \mathcal{D}(\Omega; \mathbb{C})$. Since for any distribution $L$, the linear functional

$\varphi \mapsto (-1)^{|\alpha|} \langle L, D^\alpha \varphi \rangle : \mathcal{D}(\Omega; \mathbb{C}) \to \mathbb{C}$

is a distribution, the previous identity suggests to define a distribution $D^\alpha L$ by the formula

$\langle D^\alpha L, \varphi \rangle := (-1)^{|\alpha|} \langle L, D^\alpha \varphi \rangle$

for each test function $\varphi \in \mathcal{D}(\Omega; \mathbb{C})$. Observe that

$D^\alpha L_f = L_{D^\alpha f}$

whenever $f \in C^{|\alpha|}(\Omega; \mathbb{C})$. Additional information about test functions and distributions can be found in many standard textbooks, for instance in [64, Chapter 6] or [27, Chapter 5].

### 3.2. Differential equations

A *linear differential operator* with constant coefficients is the expression

$$ A := \sum_{|\alpha|\le k} c_\alpha D^\alpha $$

where $k \in \mathbb{N}$ and $c_\alpha \in \mathbb{C}$ for each multi-index $\alpha$ with $|\alpha| \le k$. In an open set $\Omega \subset \mathbb{R}^n$ we consider two types of solutions of the partial differential equation $Au = 0$.

- A **strong solution** is a complex-valued function $u \in C^k(\Omega;\mathbb{C})$ such that $Au(x)=0$ for each $x\in\Omega$.
- A **weak solution** is a complex-valued function $u \in L^1(\Omega;\mathbb{C})$ such that $Au=0$ where $A$ is defined in Example 3.1.2, (1).

Thus $u \in L^1(\Omega;\mathbb{C})$ is a weak solution of $Au=0$ if the equality

$$ \sum_{|\alpha|\le k} (-1)^{|\alpha|} c_\alpha \int_\Omega u(x) D^\alpha \varphi(x)\, dx = \langle Au,\varphi\rangle = 0 $$

holds for each test function $\varphi \in \mathcal{D}(\Omega;\mathbb{C})$.

For a multi-index $\alpha = (\alpha_1,\ldots,\alpha_n)$ and $x = (\xi_1,\ldots,\xi_n)$ in $\mathbb{R}^n$, let

$$ x^\alpha := \xi_1^{\alpha_1}\cdots \xi_n^{\alpha_n} $$

where $\xi_i^{\alpha_i}=1$ when $\alpha_i=0$. A complex-valued function

$$ p_A : x \mapsto \sum_{|\alpha|=k} c_\alpha x^\alpha : \mathbb{R}^n \to \mathbb{C} $$

is called the *characteristic polynomial* of $A$. If $p_A(x) \ne 0$ for each $x \in \mathbb{R}^n\setminus\{0\}$, the operator $A$ is called *elliptic*. Note that the ellipticity of $A$ is determined by the *leading coefficients*, i.e., by $c_\alpha$ with $|\alpha| = k$.

**Example 3.2.1.** The following linear differential operators are elliptic.

- (1) The *Laplace* operator

$$ \Delta := D_1^2 + \cdots + D_n^2, $$

since $p_\Delta(x)=|x|^2$ for each $x\in\mathbb{R}^n$.

- (2) For $n=2$ and $i:=\sqrt{-1}$, the *holomorphic* operator

$$ \bar{\partial} := D_1 + iD_2, $$

since $p_{\bar{\partial}}(x)=\xi_1+i\xi_2$ for each $x=(\xi_1,\xi_2)\in\mathbb{R}^2$.

Clearly, each strong solution of the equation $Au = 0$ is also a weak solution. While the converse is generally false, the next theorem, proved in [64, Corollary of Theorem 8.12], asserts that strong and weak solutions are essentially the same when $A$ is an elliptic operator.

**Theorem 3.2.2.**

Let $\Omega \subset \mathbb{R}^n$ be an open set, let $A$ be a linear differential operator with constant coefficients, and let $u_w \in L^1(\Omega; \mathbb{C})$ be a weak solution of the equation $Au = 0$. If $A$ is elliptic, there is a strong solution $u_s \in C^\infty(\Omega; \mathbb{C})$ such that $u_s(x) = u_w(x)$ for almost all $x \in \Omega$.

### 3.3. Holomorphic functions

Throughout this section, we assume that $\Omega$ is an open subset of the complex plane $\mathbb{C}$. A complex-valued function $f \in C^1(\Omega; \mathbb{C})$ is called holomorphic if the Cauchy-Riemann equation

$\bar{\partial}f(z) = 0$

is satisfied for all $z \in \Omega$, or equivalently, if the complex derivative $f'(z)$ exists at each $z \in \Omega$.

Making the obvious identification between $\mathbb{C}$ and $\mathbb{R}^2$, we can talk about admissibility of complex-valued functions in the sense of Definition 2.3.1. Explicitly, $f : \Omega \to \mathbb{C}$ is admissible if there are numbers $0 \le s_k < 1$ and disjoint, possibly empty, sets $E_k$ such that $f$ is pointwise Lipschitz in $\Omega - \bigcup_{k=1}^\infty E_k$ and for each $k = 1, 2, \dots$, the following conditions hold:

- (i) $E_k$ is $\mathcal{H}^{1+s_k}$-finite, and $H_{s,k}f(z) < \infty$ for each $z \in E_k$;
- (ii) $\mathcal{H}^{1+s_k}(E_k) > 0$ implies $H_{s,k}f(z) = 0$ for each $z \in E_k$.

The meaning of the symbol $Adm(\Omega; \mathbb{C})$ is clear.

The following theorem generalizes the well-known classical result of A.S. Besicovitch [2].

**Theorem 3.3.1.**

Let $f \in Adm(\Omega; \mathbb{C})$ have the complex derivative $f'(z)$ at almost all $z \in \Omega$. Then $f$ can be redefined at the points of discontinuity so that it becomes holomorphic.

**PROOF.**

Since $f'(z)$ exists at almost all $z \in \Omega$, the Cauchy-Riemann condition $\bar{\partial}f(z) = 0$ holds for almost all $z \in \Omega$. If $z = x + iy$ and $f = u + iv$, then

$\bar{\partial}f = \frac{\partial u}{\partial x} - \frac{\partial v}{\partial y} + i \left( \frac{\partial v}{\partial x} + \frac{\partial u}{\partial y} \right) = \div(u, -v) + i \div(v, u)$

where the vector fields $(u, -v)$ and $(v, u)$ belong to $Adm(\Omega; \mathbb{R}^2)$. After a simple calculation, the integration by parts theorem yields

$\int_\Omega f \bar{\partial}\varphi = - \int_\Omega \varphi \bar{\partial}f = 0$ (*)
