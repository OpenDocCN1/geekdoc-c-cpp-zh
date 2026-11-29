
## 10.4. Duality

Let \(X^* = (X, \mathcal{U})^*\) be the dual space of a locally convex space \((X, \mathcal{U})\). Each \(x \in X\) defines a linear functional

$$f_x: x^* \mapsto \langle x^*, x \rangle: X^* \to \mathbb{R}$$

It is clear that the weak* topology \(\mathcal{W}^*\), defined at the end of Section 1.2, is the smallest locally convex topology in \(X^*\) such that the functional

$$f_x: (X^*, \mathcal{W}^*) \to \mathbb{R}$$

is continuous for each \(x \in X\). It follows from [64, Theorem 3.10 and Section 3.14] that each continuous linear functional \(f: (X^*, \mathcal{W}^*) \to \mathbb{R}\) has the form \(f = f_x\) for some \(x \in X\). Thus

$$\mathfrak{E}: x \mapsto f_x: X \to (X^*, \mathcal{W}^*)^*$$

is a surjective linear map, called the *evaluation map*. The Hahn-Banach theorem shows that \(\mathfrak{E}\) is also injective [64, Theorem 3.4, (b)].

If \(\mathcal{V}\) is a locally convex topology in \(X^*\) that is larger than \(\mathcal{W}^*\), then \((X^*, \mathcal{W}^*)^* \subset (X^*, \mathcal{V})^*\). In this case, the evaluation map

$$\mathfrak{E}: X \to (X^*, \mathcal{V})^*$$

is still defined and injective, but it may not be surjective. The Mackey-Arens theorem [27, Theorem 8.3.2], stated below without proof, describes all topologies \(\mathcal{V}\) in \(X^*\) such that \((X^*, \mathcal{V})^* = (X^*, \mathcal{W}^*)^*\), or equivalently, such that the evaluation map \(\mathfrak{E}: X \to (X^*, \mathcal{V})^*\) is injective.

The *smallest* locally convex topology in \(X\) for which all linear functionals in \((X, \mathcal{U})^*\) are still continuous is called the *weak topology* in \(X\), denoted by \(\mathcal{W}\). In other words, \(\mathcal{W}\) is the smallest locally convex topology in \(X\) such that \((X, \mathcal{W})^* = (X, \mathcal{U})^*\). A set \(E \subset X\) is called *weakly compact* if it is compact in \((X, \mathcal{W})\). For emphasis, compact subsets of \((X, \mathcal{U})\) are sometimes called *originally compact*.

**Theorem 10.4.1 (Mackey-Arens).** Let \((X, \mathcal{U})\) be a locally convex space, let \(\mathcal{W}\) be the weak topology in \(X\), and let \(\mathcal{V}\) be a locally convex topology in the dual space \(X^* = (X, \mathcal{U})^*\). The evaluation map

$$\mathfrak{E}: X \to (X^*, \mathcal{V})^*$$

is bijective if and only if there is a family \(\mathcal{C}\) consisting of weakly compact subsets of \(X\) such that \(\mathcal{V}\) is defined by seminorms

$$\|x^*\|_C := \sup\{|\langle x^*, x\rangle| : x \in C\}$$

where \(x^* \in X^*\) and \(C \in \mathcal{C}\).

For a locally convex space \((X, \mathcal{U})\), the strong topology \(\mathfrak{S}^*\) in \((X, \mathcal{U})^*\) is defined at the end of Section 1.2. It can be described as the topology of uniform convergence on each bounded subset of \((X, \mathcal{U})\).

**Corollary 10.4.2.** Let \(\mathcal{C} = \{C_k\}\) be a localizing sequence in a locally convex space \((X, \mathcal{U})\), and let \(\mathcal{U}_{\mathcal{C}}\) be the localization of \(\mathcal{U}\) by \(\mathcal{C}\). If \(X^* = (X, \mathcal{U}_{\mathcal{C}})^*\), then the evaluation map \(\mathfrak{E} : X \to (X^*, \mathfrak{S}^*)^*\) is bijective.

**Proof.** By Theorem 10.3.3, (2), each bounded subset of \((X, \mathcal{U}_{\mathcal{C}})\) is contained in some \(C_k\). Thus the strong topology \(\mathfrak{S}^*\) in \(X^*\) is defined by seminorms

$$\|x^*\|_{C_k} = \sup\{|\langle x^*, x\rangle| : x \in C_k\}$$

where \(x^* \in X^*\) and \(k = 1,2,\ldots\). As each \(C_k\) is originally compact, it is weakly compact. The corollary follows from Mackey-Arens theorem. In fact, the strong topology \(\mathfrak{S}^*\) is the *Arens topology* in \(X^*\); see [27, Section 8.3.3]. \(\square\)

In Bourbaki's terminology, Corollary 10.4.2 states that the space \((X, \mathcal{U}_{\mathcal{C}})\) is *semireflexive* [9, page 87].

## 10.5. The space \(BV_c(\Omega)\)

We assume that \(\Omega \subset \mathbb{R}^n\) is a fixed open set, and let

$$BV_c(\Omega) := \{f \in BV(\mathbb{R}^n) : \operatorname{spt} f \subset \Omega\}.$$

**Remark 10.5.1.** Since the elements of \(BV(\mathbb{R}^n)\) are equivalence classes, the definition of \(BV_c(\Omega)\) is meaningful only in light of Convention 1.3.2, according to which we assume that for each \(f \in BV(\Omega)\),

$$\operatorname{spt} f = \operatorname{ess\,spt} f.$$

We define the original topology \(\mathfrak{U}\) in \(BV_c(\Omega)\) as the metric topology given by the \(L^1\) norm \(\|\cdot\|_{L^1(\Omega)}\). Choose open sets \(\Omega_k \Subset \Omega_{k+1}\) so that \(\Omega = \bigcup_{k=1}^\infty \Omega_k\). Using Theorem 5.5.12, observe that

$$BV_k := \{g \in BV_c(\Omega) : \operatorname{spt} g \subset \operatorname{cl}\Omega_k \text{ and } \|Dg\|(\Omega) \le k\}$$

are compact subsets of a normed space \((BV_c(\Omega), \|\cdot\|_{L^1(\Omega)})\). It follows that \(\{BV_k\}\) is a localizing sequence. Throughout the remainder of this book, we denote by \(\mathcal{T}\) the localized topology \(\mathfrak{U}_{(BV_k)}\). If \(X \subset BV_c(\Omega)\) and no confusion is possible, we write \((X,\mathcal{T})\) instead of the cumbersome \((X,\mathcal{T}\llcorner X)\).

Letting \(\mathcal{D}_k = BV_k \cap \mathcal{D}(\Omega)\), we have two topologies in \(\mathcal{D}(\Omega)\):

$$\mathcal{T} := \mathcal{T}\llcorner \mathcal{D}(\Omega) \quad \text{and} \quad \tilde{\mathcal{T}} := [\mathfrak{U}\llcorner \mathcal{D}(\Omega)]_{\{\mathcal{D}_k\}}.$$

The inclusion \(\mathcal{T}\llcorner \mathcal{D}(\Omega) \subset \tilde{\mathcal{T}}\) may be proper, and the topology \(\tilde{\mathcal{T}}\) may not be locally convex. By Proposition 10.2.2 (2), the necessary condition for the equality \(\mathcal{T}\llcorner \mathcal{D}(\Omega) = \tilde{\mathcal{T}}\) is that \(\mathcal{T}\llcorner \mathcal{D}(\Omega)\) is a sequential topology. It is easy to see that this condition is also sufficient. Whether it holds is unclear.

**Proposition 10.5.2.** A linear functional \(F : \mathcal{D}(\Omega) \to \mathbb{R}\) is a charge if and only if it is \(\mathcal{T}\) continuous.

**Proof.** Assume \(F\) is a charge. Fix \(k \in \mathbb{N}\) and choose \(\varepsilon > 0\). By Definition 10.1.2, there is \(\theta > 0\) such that \(F(\varphi) \le \varepsilon\|\varphi\|_{L^1(\Omega_k)} + 2\varepsilon k\) for each \(\varphi \in \mathcal{D}_{2k}\). If \(\varphi, \psi \in \mathcal{D}_k\) and \(\|\varphi - \psi\|_{L^1(\Omega_k)} < \varepsilon\), then \(\varphi - \psi \in \mathcal{D}_{2k}\) and

$$F(\varphi) - F(\psi) = F(\varphi - \psi) \le (\theta + 2k)\varepsilon.$$

Thus \(F \llcorner \mathcal{D}_k\) is uniformly \(\mathfrak{U}\) continuous. By Lemma 5.5.6, the space \((BV_k, \mathfrak{U})\) is the completion of \((\mathcal{D}_k, \mathfrak{U})\). We infer that \(F\) has a unique \(\mathfrak{U}\) continuous extension to \(BV_k\). As this is true for each \(k \in \mathbb{N}\), the functional \(F\) has an extension to \(BV_c(\Omega)\), which is \(\mathcal{T}\) continuous by Proposition 10.2.1, (ii). In particular, \(F\) is \(\mathcal{T}\) continuous.

Conversely, assume \(F\) is \(\mathcal{T}\) continuous, and hence \(\tilde{\mathcal{T}}\) continuous according to Proposition 10.2.1, (3). Choose \(\varepsilon > 0\) and an open set \(U \Subset \Omega\). Find \(k \in \mathbb{N}\) with \(U \subset \Omega_k\). Since \(F\) is \(\mathfrak{U}\) continuous in \(\mathcal{D}_k\), there is \(\eta > 0\) such that \(F(\psi) \le \varepsilon\) for every \(\psi \in \mathcal{D}(U)\) satisfying \(\|D\psi\|_{L^1(U;\mathbb{R}^n)} \le 1\) and \(\|\psi\|_{L^1(U)} \le \eta\). Now let \(\theta := \varepsilon/\eta\), and select \(\varphi \in \mathcal{D}(U)\) so that \(\|D\varphi\|_{L^1(U;\mathbb{R}^n)} = 1\). Letting \(c := \|\varphi\|_{L^1(U)}\), we distinguish two cases.

- (i) If \(c \le \eta\), then \(F(\varphi) \le \varepsilon = \varepsilon\|D\varphi\|_{L^1(U;\mathbb{R}^n)}\).
- (ii) If \(c > \eta\), let \(\psi := (\eta/c)\varphi\). As \(\|\psi\|_{L^1(U)} = \eta\) and
  $$\|D\psi\|_{L^1(U;\mathbb{R}^n)} = (\eta/c)\|D\varphi\|_{L^1(U;\mathbb{R}^n)} = \eta/c < 1,$$
  we obtain \(F(\psi) \le \varepsilon = \eta\theta\), and consequently
  $$F(\varphi) = (c/\eta)F(\psi) \le c\theta = \theta\|\varphi\|_{L^1(U)}.$$
