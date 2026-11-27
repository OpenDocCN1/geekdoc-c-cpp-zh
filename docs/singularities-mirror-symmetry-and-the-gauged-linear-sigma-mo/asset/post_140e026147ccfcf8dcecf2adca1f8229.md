
The definition should at least include the transversal case as a special case, and we require that $[X]^{\text{vir}}$ remains the same as a class in $A_{m-r}(W)$ when we vary the section $s$. This requirement forces $[X]^{\text{vir}}$ to be the Euler class $e(E)$ of $E$, in other words,

$$
[X]^{\text{vir}} = e(E) \in A_{m-r}(W).
$$

In many situations, such as defining invariants via moduli spaces, it is better to have $[X]^{\text{vir}} \in A_{m-r}(X)$. Based on previous discussions, we should look at a class $[X]^{\text{vir}} \in A_{m-r}(X)$ such that

$$
\iota_*[X]^{\text{vir}} = e(E) \in A_{m-r}(W),
$$

where \(\iota: X \to W\) denotes the natural inclusion map. The way to do it is to use the localized Euler class (see [F]). Let's discuss briefly the definition, and one can consult Fulton's book [F] for a more precise and in-depth explanation.

Because $X$ is a closed subscheme of $W$, it has an ideal sheaf $\mathcal{I}_X$. The normal cone of $X$ in $W$ is defined by

$$
C_{X \subset W} = \text{Spec} \left( \bigoplus_{n=0}^\infty \frac{\mathcal{I}_X^n}{\mathcal{I}_X^{n+1}} \right).
$$

When $X$ is smooth, the normal cone is the normal bundle

$$
N_{X \subset W} = \text{Spec} \left( \bigoplus_{n=0}^\infty \text{Sym}^n \frac{\mathcal{I}_X}{\mathcal{I}_X^2} \right).
$$

The normal cone \(C_{X \subset W}\) is a subcone of \(E|_X\). Let

$$
s_E: X \to E|_X
$$

be the zero section of \(E\). Consider the Gysin map

$$
s_E^!: A_*(E|_X) \cong A_{*-r}(X).
$$

We define the localized Euler class

$$
e_{\text{loc}}(E, s) = s^!(C_{X \subset W}) \in A_{m-r}(X).
$$

Now we define the virtual cycle of \(X\) to be

$$
[X]^{\text{vir}} := e_{\text{loc}}(E, s).
$$

Now, \(\iota_*(e_{\text{loc}}(E, s))\) is a class in \(A_{m-r}(W)\). By our previous requirement of virtual cycles, we should have

$$
\iota_*(e_{\text{loc}}(E, s)) = e(E).
$$

This is indeed the case from Prop. 14.1 (a) in [F].

## 2.2. Normal cones.

We discuss in detail the concept of normal cones. The explicit expression of normal cones can help us to understand the cosection localization in a later section.

Let's look at MacPherson's graph construction of the normal cone. With the same setup as the previous subsection, consider the following injective map

(2.1)
$$
W \times \mathbb{C}^* \to \mathbb{P}(E \oplus \mathbb{C}_W) \times \mathbb{C},
$$
$$
(x, t) \mapsto ([\kappa(x), t\iota, t]),
$$

where \(C_W = W \times \mathbb{C}\), and recall that \(s\) is a section of \(E\). Under the identification

$$
\mathbb{P}(E \oplus C_W)|_{(t \neq 0)} \times \mathbb{C} \cong E \times \mathbb{C},
$$

the map (2.1) can be rewritten as

$$
W \times \mathbb{C}^* \to E \times \mathbb{C}, \quad (x, t) \to (t^{-1}s(x), t).
$$

We blow up \(W \times \mathbb{C}\) along \(X \times 0\) to get \(\widetilde{W \times \mathbb{C}}\) and obtain a morphism

(2.2)
$$
\widetilde{W \times \mathbb{C}} \to \mathbb{P}(E \oplus C_W) \times \mathbb{C}.
$$

The closure of the image of \(W \times \mathbb{C}^*\) in \(\mathbb{P}(E \oplus C_W) \times \mathbb{C}\) is the image of the morphism (2.2). Let \(\widetilde{W}\) be the strict transform of \(W \times 0\) in \(\widetilde{W \times \mathbb{C}}\), which is also the blowup of \(W\) along \(X\). Define

$$
M^0_{X/W} := \widetilde{W \times \mathbb{C}} - \widetilde{W} \to \mathbb{P}(E \oplus C_W) \times \mathbb{C}.
$$

Let \(\rho: M^0_{X/W} \to \mathbb{C}\) be the natural projection map. Then the fiber \(\rho^{-1}(t)\) is \(W\) for \(t \neq 0\), and we have the trivial embedding

$$
X \times \mathbb{C}^* \hookrightarrow W \times \mathbb{C}^*,
$$

since the blowup only changes the central fiber.

On the other hand, \(\rho^{-1}(0) = C_{X \subset W}\) is exactly the normal cone of \(X\) in \(W\) with \(X\) embedded in the cone \(C_{X \subset W}\) as the zero section. Therefore, the map

$$
X \times \mathbb{C} \to M^0_{X/W}
$$

gives the deformation of the embedding of \(X\) in \(W\) to the embedding of \(X\) in the normal cone \(C_{X \subset W}\) as the zero section. We call \(M^0_{X/W}\) the space of the deformation of \(W\) to the normal cone \(C_{X \subset W}\).

To understand the construction better and see why \(\rho^{-1}(0)\) is exactly the normal cone \(C_{X \subset W}\) of \(X\) in \(W\), we can look at the local model following [**F**].

Let \(W = \text{Spec}B\), let \(E = \mathbb{C}_{W|W}^r\), let \(s = (f_1, \dots, f_r)\), and \(I = (f_1, \dots, f_r) \subset B\) be the ideal of \(X\). The blowup and the map (2.2) can be described by

$$
\text{Proj} \bigoplus_{n=0}^\infty (I, t)^n \to \text{Proj}(B[x_1, \dots, x_r, T]) \times \mathbb{C}.
$$

Algebraically, it can be described by

$$
B[x_1, \dots, x_r, T] \otimes \mathbb{C}[t] \to S^\bullet := \bigoplus_{n=0}^\infty (I, t)^n,
$$

$$
x_i \to f_i, \quad T \to t,
$$

$$
t \to t.
$$

Let \(S^n\) be the group of degree \(n\) homogeneous elements in \(S^\bullet\):

$$
S^n = (I, t)^n = I^n + I^{n-1}t + \dots + It^{n-1} + Bt^n + Bt^{n+1} + \dots
$$

Away from the infinity, we have

$$
(S^\bullet)_{(t)} = \dots \oplus I^{-1}t^{-n} \oplus \dots \oplus It^{-1} \oplus B \oplus Bt \oplus \dots
$$

Geometrically, \((S^\bullet)_{(t)}\) is the coordinate ring of \(M^0_{X/W}\); equivalently, we have

$$
\text{Spec}((S^\bullet)_{(t)}) = M^0_{X/W}.
$$

Restricting to the fiber $t=0$, we obtain a surjective map

$$
B[x_1, \dots, x_r, T]_{(T)} \otimes \frac{\mathbb{C}[t]}{(t)} \to \frac{(S^\bullet)_{(t)}}{(t)(S^\bullet)_{(t)}} = \bigoplus_n \frac{I^n}{I^{n+1}} t^{-n},
$$

which induces the homomorphisms

$$
B\left[\frac{x_1}{T}, \dots, \frac{x_r}{T}\right] \to B\left[\frac{x_1}{T}, \dots, \frac{x_r}{T}\right] \to \bigoplus_n \frac{I^n}{I^{n+1}} t^{-n} = \bigoplus_n \frac{I^n}{I^{n+1}}, \quad \frac{x_i}{T} \to \frac{f_i}{t}.
$$

Back to spaces, we get the embeddings

$$
C_{X \subset W} = \text{Spec} \left( \bigoplus_n \frac{I^n}{I^{n+1}} \right) \to E|_X \to E.
$$

Now we see that $\rho^{-1}(0)$ is the normal cone $C_{X \subset W}$, which is a subcone of $E|_X$.

## 2.3. Obstruction theory.

Consider the Example in §2.1: the set $X \subset W$ is given by the zero locus $s^{-1}(0)$ of a nonzero section $s$ of a rank-$r$ vector bundle $\pi: E \to W$. In this case, $X$ can also be written as the zero locus of $(s, 0): W \to E \oplus \mathbb{C}_W$. Clearly,

$$
e(E \oplus \mathbb{C}_W) \neq e(E).
$$

Thus, the virtual cycle $[X]^{\text{vir}}$ depends on how $X$ is defined. The obstruction theory provides a venue for a correct definition of the virtual cycle. We can look at the basic example again to get ideas of how the obstruction theory works.

### EXAMPLE 2.2.

Consider the local case where $W = \text{Spec}B$, $B = \mathbb{C}[x_1, \dots, x_m]$, $E = \mathbb{C}_W^{\oplus r}$, $s(x) = (f_1(x), \dots, f_r(x))$, $I = (f_1, \dots, f_r)$, and $X = \text{Spec}(B/I)$, which is the zero locus of the section $s$. Assume, without loss of generality, $s(\vec{0}) = 0$. Consider an exact sequence

$$
0 \to J \to A' \to A \to 0,
$$

where $A, A'$ are artinian rings and $J \cdot m_{A'} = 0$ for the maximal ideal $m_{A'}$ of $A'$. Here, we have $A'/m_{A'} \cong \mathbb{C} \cong A/m_A$. Let $p$ be the point of $\text{Spec}A$ corresponding to the maximal ideal $m_A$ and let $p'$ be the point of $\text{Spec}A'$ corresponding to the maximal ideal $m_{A'}$. Consider the following problem of extensions. Given the maps below:

$$
(\text{Spec}A, p) \xrightarrow{\Phi} (X, \vec{0}) \quad \downarrow \iota \quad (\text{Spec}A', p'),
$$

where \(\iota\) is the closed immersion, there is a map \(\Phi'\) from \(\text{Spec}A'\) to \(X\) extending the map \(\Phi\)? Writing in the algebraic setup, we obtain the extension problem of, given a map \(\varphi\), finding a map \(\varphi_{A'}\) from \(B/I\) to \(A'\) to make the diagram commutative:

![](img/7f7c40051ee673381f85912431adc094_82_0.png)

Since \( W \) is smooth, or since \( B \) is a free polynomial ring, the map

$$
B \to B/I \to A
$$

can be lifted to the map \(\bar{\varphi}: B \to A'\). Specifically, we choose \( x'_i \in A' \) such that \(\pi(x'_i) = \varphi([x_i]) \in A\), where \( [x_i] \in B/I \) is the image of \( x_i \in B \). Then \( x'_i \in m_{A'} \). Define the map \(\tilde{\varphi}\) by letting \(\tilde{\varphi}(x_i) = x'_i\). We remark that for a different choice \(\bar{x}'_i\), we have \(\bar{x}'_i - x'_i \in J\). We also have

$$
\pi(f_i(\bar{x}')) = f_i(\pi(x'_1), \dots, \pi(x'_m)) = \varphi(f_i(x_1, \dots, x_m) \mod I) = 0.
$$

Thus, we have \( f_i(x'_1, \dots, x'_m) \in J \).

For simplicity, we let \(\bar{x}' = (x'_1, \dots, x'_m)\). We want to see if we can find a map \(\varphi_{A'}\) making the following diagram commutative:

![](img/7f7c40051ee673381f85912431adc094_82_1.png)

It is easy to see that, if

(2.3)
$$
f_i(x'_1, \dots, x'_m) = 0 \quad \text{for all } i,
$$

then \(\tilde{\varphi}\) will send the ideal \( I \) to zero. Thus, we get the induced map \(\varphi_{A'}\). However, (2.3) may not hold. Since there is some freedom to choose \( x'_i \), the remedy is to change the map \(\tilde{\varphi}\) to \(\tilde{\varphi}_\delta\) by changing the choice of \( x'_i \); that is, we change \( x'_i \) to \( x'_i + \delta_i \) for \( \delta_i \in J \). Thus, we hope to define the map

$$
\tilde{\varphi}_\delta(x_i) := x'_i + \delta_i, \quad \delta_i \in J
$$

such that for all \( i \), we have

(2.4)
$$
f_i(x'_1 + \delta_1, \dots, x'_m + \delta_m) = 0.
$$

Notice that, by the Taylor expansion, we have

$$
f_i(x'_1 + \delta_1, \dots, x'_m + \delta_m) = f_i(x'_1, \dots, x'_m) + \sum_{j=1}^m \frac{\partial f_i}{\partial x_j}(x'_1, \dots, x'_m)\delta_j,
$$

since \(\delta_k \cdot \delta_k \in J^2 \subset J \cdot m_{A'} = 0\). Therefore, a map \(\tilde{\varphi}_\delta\) satisfying the property (2.4) exists if we can find \(\delta_1, \dots, \delta_m \in J\) such that

(2.5)
$$
\sum_{j=1}^m \frac{\partial f_i}{\partial x_j}(x'_1, \dots, x'_m)\delta_j = -f_i(x'_1, \dots, x'_m) \in J \quad \text{for all } i.
$$
