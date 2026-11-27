
Note that for any $g \in \mathbb{C}[x_1, ..., x_m]$, by the Taylor expansion, we have

$g(x'_1, ..., x'_m) = g(\vec{0}) + \sum_{j=1}^m \frac{\partial g}{\partial x_j}(\vec{0})x'_j + \text{higher order terms},$

$g(x'_1, ..., x'_m) \cdot \delta_i = g(\vec{0})\delta_i + \sum_{j=1}^m \frac{\partial g}{\partial x_j}(\vec{0})x'_j\delta_i + \delta_i \cdot (\text{higher order terms})$

$= g(\vec{0})\delta_i, \text{ since } x'_j \delta_i \in m_{A'} \cdot J = 0.$

Therefore, (2.5) is equivalent to the following equation:

(2.6) $\sum_{j=1}^m \frac{\partial f_i}{\partial x_j}(\vec{0})\delta_j = -f_i(x'_1, ..., x'_m) \in J \text{ for all } i.$

Let $ds|_{\vec{0}}$ denote the linear transformation

$$
\begin{pmatrix} \frac{\partial f_1}{\partial x_1}(\vec{0}) & \cdots & \frac{\partial f_1}{\partial x_m}(\vec{0}) \\ \vdots & \vdots & \vdots \\ \frac{\partial f_r}{\partial x_1}(\vec{0}) & \cdots & \frac{\partial f_r}{\partial x_m}(\vec{0}) \end{pmatrix} \cdot \begin{pmatrix} \delta_1 \\ \vdots \\ \delta_m \end{pmatrix} = \begin{pmatrix} \sum_{i=1}^m \frac{\partial f_1}{\partial x_i}(\vec{0})\delta_i \\ \vdots \\ \sum_{i=1}^m \frac{\partial f_r}{\partial x_i}(\vec{0})\delta_i \end{pmatrix} .
$$

The linear system (2.6) with unknowns $\delta_i$ may not always have solutions. We can phrase this question in the following way: the linear system (2.6) has solutions if and only if

$$
\begin{bmatrix} (-f_1(\vec{x}')) \\ \vdots \\ (-f_r(\vec{x}')) \end{bmatrix} = 0 \in \text{Coker}(ds|_{\vec{0}}: T_W|_{\vec{0}} \to E|_{\vec{0}}) \otimes J.
$$

Naturally, we can define the so called obstruction class to be

(2.7) $\text{ob}(A', J, \varphi) = \begin{bmatrix} (-f_1(\vec{x}')) \\ \vdots \\ (-f_r(\vec{x}')) \end{bmatrix} \in \text{Coker}(ds|_{\vec{0}}: T_W|_{\vec{0}} \to E|_{\vec{0}}) \otimes J.$

By the same argument as above, ob$(A', J, \varphi)$ doesn't depend upon the choice of $x'$.

The computations above tell us that the concept of the obstruction characterizes the lifting problem

$\text{ob}(A', J, \varphi) = 0$

if and only if (2.6) has a solution if and only if (2.4) has a solution if and only if $\varphi_{A'}$ exists.

We also know more. If ob$(A', J, \varphi) = 0$, the set of possible liftings $\varphi_{A'}$ is identified non naturally with Ker$(ds|_{\vec{0}})$, and, more precisely, is a Ker$(ds|_{\vec{0}})$-torsor.

Now we can give a definition of the obstruction theory.

### Definition 2.3.

Let $(X, p)$ be a pointed space. Let $A$ be an artinian ring, let $I \subset A$ be an ideal with $I \cdot m_A = 0$, and let $\varphi$ be a morphism $\phi: \text{Spec } A/I \to X$ such that $\varphi(0) = p$, where $0$ is the closed point of $\text{Spec } A/I$ corresponding to the maximal ideal $m_A$. An obstruction theory for $(X, p)$ with coefficients in a finite dimensional C-vector space $V$ is an association of a class $\text{ob}(A, I, \phi) \in V \otimes I$ to each triple $(A, I, \phi)$ as above, such that

- (1) $\text{ob}(A, I, \phi) = 0$ if and only if there is an extension $\tilde{\phi}: \text{Spec } A \to X$ of $\phi$;
- (2) $\text{ob}(A, I, \phi)$ satisfies a base change property.

In Example 2.2, we saw an obstruction theory of $(X, \tilde{X})$ with coefficients in the vector space $\text{Coker}(ds|_l)$.

Why does the obstruction theory lead to the correct definition of virtual cycles?

Let $(X, p)$ be a pointed space with an obstruction theory in a vector space $V$. Let $\hat{X}$ be the formal completion of $X$ at $p$ and let $n = \dim T_p X$. Take a basis $\{z_1, ..., z_n\}$ of the cotangent space $T_p^* X$. Kuranishi's construction gives a pair $(l, \phi)$:

```
l: \hat{X} \to \hat{W} = \text{Spec } \mathbb{C}[[z_1, ..., z_n]], \quad \Phi: \hat{W} \to V
```

such that $\hat{X}$ is the zero locus of $\Phi$. If we define a section

```
s(z_1, ..., z_n) = ((z_1, ..., z_n), \Phi(z_1, ..., z_n)) \in \hat{W} \times V
```

of the vector bundle $\hat{W} \times V$ over $\hat{W}$, then the obstruction theory, defined via the section $s$ as discussed in Example 2.2, agrees with the given obstruction theory. Therefore, we can use the localized Euler class to define the virtual cycle of $(X, p)$. Since we only use Kuranishi's method to illustrate a geometric realization of a space $X$ with an obstruction theory as the zero locus of a section of a vector bundle, and we won't use it to define the virtual cycle, we won't discuss it in detail.

However, both Definition 2.3 and Kuranishi's method are local in nature, i.e., we only consider the germ $X$ of $X$ at $p$. To get a global treatment, we need the perfect obstruction theory defined as follows:

### DEFINITION 2.4.

A perfect obstruction theory for a scheme $X$ is given by a perfect complex $T^{\bullet}: [T^0 \to T^1]$ in $D^b(X)$ such that for any triple $(A, I, \phi)$, where $A$ is a C-algebra, where $I \subset A$ is an ideal such that $I^2 = 0$, and where $\phi: \text{Spec } A/I \to X$ is a morphism, there exists $\text{ob}(A, I, \phi) \in h^1(T^{\bullet} \otimes_{\mathcal{O}_X} I)$ such that

- (1) $\text{ob}(A, I, \phi) = 0$ if and only if there exists an extension $\tilde{\phi}: \text{Spec } A \to X$ of $\phi$;
- (2) If $\text{ob}(A, I, \phi) = 0$, the space of all extensions $\tilde{\phi}$ are parameterized by $h^0(T^{\bullet} \otimes_{\mathcal{O}_X} I)$;
- (3) $\text{ob}(A, I, \phi)$ satisfies some base change property.

A perfect complex is a complex which is locally quasi-isomorphic to a bounded complex of locally free sheaves of finite ranks. For the perfect complex $T^{\bullet}: [T^0 \to T^1]$ in the definition, essentially we can locally replace $[T^0 \to T^1]$ by a complex of locally free sheaves of finite ranks $[E^0 \to E^1]$ and replace $h^1(T^{\bullet} \otimes_{\mathcal{O}_X} I)$ by the kernel and cokernel of the morphism $E^0 \otimes_{\mathcal{O}_X} I \to E^1 \otimes_{\mathcal{O}_X} I$ for $i = 0, 1$ respectively.

In Example 2.2, we see that $X = s^{-1}(0)$ has a perfect obstruction theory. The perfect complex can be chosen as

```
T^{\bullet}: [\Omega^1_{\hat{W}}|_X \xrightarrow{ds} E_X|_X].
```

It gives an obstruction theory by the computations in Example 2.2.

In the next section, we will discuss how to define the virtual cycle of $X$ that is endowed with a perfect obstruction theory.

## 3. Virtual cycles via intrinsic normal cone (global)

From the discussion in the previous section, we see that a pointed space \((X, p)\), endowed with an obstruction theory with coefficients in a vector space \(V\), can be written as a zero locus of a section of a vector bundle over a bigger smooth space, at least formally. Such \(X\) has a fundamental class as defined in the previous section. However, since the Kuranishi method is local, and hence the normal cone is local, to glue these normal cones is a hard problem, which was solved by J. Li and G. Tian in [LT1]. On the other hand, given a scheme \(X\), there is a complex \(\mathbb{L}^\bullet_X\) in the derived category \(D(\mathcal{O}_{X_{cl}})\), which is a generalization of the sheaf of Kähler differentials of \(X\). The deformation-obstruction theory of \(X\) can be understood and stated via the cotangent complex (see §10 in [H]). In [BF], K. Behrend and B. Fantechi used cotangent complex to define an intrinsic normal cone for \(X\) equipped with a perfect obstruction theory. Furthermore under a mild condition of the perfect obstruction theory, one can define the virtual cycle \([X]^{vir}\), in other words, the fundamental class of \(X\).

In this section, we follow the approach in [BF] to define virtual cycles. Therefore, we discuss cotangent complex \(\mathbb{L}^\bullet\) and its truncate \(\mathbb{L}^{\bullet \ge -2}\) in detail. We state briefly the setup and the results on obstruction theory via cotangent complex. Finally, we introduce intrinsic normal cones and the construction of virtual cycles via intrinsic normal cones.

### 3.1. Cotangent complex.

Given a smooth nonsingular variety \(X\), the tangent bundle \(T_X\) of \(X\), or equivalently, its dual \(T_X^*\), contains a lot of important geometric information about \(X\). When \(X\) is not smooth, the cotangent bundle \(T_X^*\) is replaced by the sheaf of Kähler differentials \(\Omega_X\). For a morphism of schemes \(f: X \to Y\), we have the sheaf of relative Kähler differentials \(\Omega_{X/Y}\) on \(X\). Sheaves of relative Kähler differentials satisfy the following property: for morphisms of schemes,

```
\(X \xrightarrow{f} Y \xrightarrow{g} Z,\)
```

we have an exact sequence

```
(3.1) 
\(f^* \Omega_{Y/Z} \to \Omega_{X/Z} \to \Omega_{X/Y} \to 0.\)
```

Just as \(\Omega_X\) is not locally free when \(X\) is not nonsingular, the leftmost map in the exact sequence (3.1) is not injective in general, and hence, the exact sequence is not a short exact sequence. One way to resolve the failure of (3.1) being a short exact sequence is to expand our horizon to derived categories. The sheaf of relative Kähler differentials \(\Omega_{X/Y}\) is replaced by the cotangent complex \(\mathbb{L}^\bullet_{X/Y} \in D(\mathcal{O}_{X_{cl}})\), and the exact sequence (3.1) is replaced by the distinguished triangle

```
(3.2) 
\(Lf^* L^\bullet_{Y/Z} \to \mathbb{L}^\bullet_{X/Z} \to \mathbb{L}^\bullet_{X/Y} \to Lf^* L^\bullet_{Z/Y}[1].\)
```

Under some mild conditions, \(\mathbb{L}^\bullet_{X/Y}\) can be represented by a complex

```
\(\dots L^{-3} \to L^{-2} \to L^{-1} \to L^0,\)
```

such that \(H^0(\mathbb{L}^\bullet_{X/Y}) = \Omega_{X/Y}\). When the morphism \(f: X \to Y\) is smooth,

```
\(\mathbb{L}^\bullet_{X/Y} = \Omega_{X/Y}.\)
```
