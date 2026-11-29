We define the original topology \(\mathfrak{U}\) in \(BV_c(\Omega)\) as the metric topology given by the \(L^1\) norm \(\|\cdot\|_{L^1(\Omega)}\). Choose open sets \(\Omega_k \Subset \Omega_{k+1}\) so that \(\Omega = \bigcup_{k=1}^\infty \Omega_k\). Using Theorem 5.5.12, observe that

$$BV_k := \{g \in BV_c(\Omega) : \operatorname{spt} g \subset \operatorname{cl}\Omega_k \text{ and } \|Dg\|(\Omega) \le k\}$$

are compact subsets of a normed space \((BV_c(\Omega), \|\cdot\|_{L^1(\Omega)})\). It follows that \(\{BV_k\}\) is a localizing sequence. Throughout the remainder of this book, we denote by \(\mathcal{T}\) the localized topology \(\mathfrak{U}_{(BV_k)}\). If \(X \subset BV_c(\Omega)\) and no confusion is possible, we write \((X,\mathcal{T})\) instead of the cumbersome \((X,\mathcal{T}\llcorner X)\).

Letting \(\mathcal{D}_k = BV_k \cap \mathcal{D}(\Omega)\), we have two topologies in \(\mathcal{D}(\Omega)\):

$$\mathcal{T} := \mathcal{T}\llcorner \mathcal{D}(\Omega) \quad \text{and} \quad \tilde{\mathcal{T}} := [\mathfrak{U}\llcorner \mathcal{D}(\Omega)]_{\{\mathcal{D}_k\}}.$$

The inclusion \(\mathcal{T}\llcorner \mathcal{D}(\Omega) \subset \tilde{\mathcal{T}}\) may be proper, and the topology \(\tilde{\mathcal{T}}\) may not be locally convex. By Proposition 10.2.2 (2), the necessary condition for the equality \(\mathcal{T}\llcorner \mathcal{D}(\Omega) = \tilde{\mathcal{T}}\) is that \(\mathcal{T}\llcorner \mathcal{D}(\Omega)\) is a sequential topology. It is easy to see that this condition is also sufficient. Whether it holds is unclear.

# **Proposition 10.5.2.** A linear functional \(F : \mathcal{D}(\Omega) \to \mathbb{R}\) is a charge if and only if it is \(\mathcal{T}\) continuous.

PROOF. Assume \(F\) is a charge. Fix \(k \in \mathbb{N}\) and choose \(\varepsilon > 0\). By Definition 10.1.2, there is \(\theta > 0\) such that \(F(\varphi) \le \varepsilon\|\varphi\|_{L^1(\Omega_k)} + 2\varepsilon k\) for each \(\varphi \in \mathcal{D}_{2k}\). If \(\varphi, \psi \in \mathcal{D}_k\) and \(\|\varphi - \psi\|_{L^1(\Omega_k)} < \varepsilon\), then \(\varphi - \psi \in \mathcal{D}_{2k}\) and

$$F(\varphi) - F(\psi) = F(\varphi - \psi) \le (\theta + 2k)\varepsilon.$$

Thus \(F \llcorner \mathcal{D}_k\) is uniformly \(\mathfrak{U}\) continuous. By Lemma 5.5.6, the space \((BV_k, \mathfrak{U})\) is the completion of \((\mathcal{D}_k, \mathfrak{U})\). We infer that \(F\) has a unique \(\mathfrak{U}\) continuous extension to \(BV_k\). As this is true for each \(k \in \mathbb{N}\), the functional \(F\) has an extension to \(BV_c(\Omega)\), which is \(\mathcal{T}\) continuous by Proposition 10.2.1, (ii). In particular, \(F\) is \(\mathcal{T}\) continuous.

Conversely, assume \(F\) is \(\mathcal{T}\) continuous, and hence \(\tilde{\mathcal{T}}\) continuous according to Proposition 10.2.1, (3). Choose \(\varepsilon > 0\) and an open set \(U \Subset \Omega\). Find \(k \in \mathbb{N}\) with \(U \subset \Omega_k\). Since \(F\) is \(\mathfrak{U}\) continuous in \(\mathcal{D}_k\), there is \(\eta > 0\) such that \(F(\psi) \le \varepsilon\) for every \(\psi \in \mathcal{D}(U)\) satisfying \(\|D\psi\|_{L^1(U:\mathbb{R}^n)} \le 1\) and \(\|\psi\|_{L^1(U)} \le \eta\). Now let \(\theta := \varepsilon/\eta\), and select \(\varphi \in \mathcal{D}(U)\) so that \(\|D\varphi\|_{L^1(U:\mathbb{R}^n)} = 1\). Letting \(c := \|\varphi\|_{L^1(U)}\), we distinguish two cases.

+   (i) If \(c \le \eta\), then \(F(\varphi) \le \varepsilon = \varepsilon\|D\varphi\|_{L^1(U:\mathbb{R}^n)}\).
+   (ii) If \(c > \eta\), let \(\psi := (\eta/c)\varphi\). As \(\|\psi\|_{L^1(U)} = \eta\) and
+   
+   $$\|D\psi\|_{L^1(U:\mathbb{R}^n)} = (\eta/c)\|D\varphi\|_{L^1(U:\mathbb{R}^n)} = \eta/c < 1,$$

we obtain \(F(\psi) \le \varepsilon = \eta\theta\), and consequently

$$F(\varphi) = (c/\eta)F(\psi) \le c\theta = \theta\|\varphi\|_{L^1(U)}.$$