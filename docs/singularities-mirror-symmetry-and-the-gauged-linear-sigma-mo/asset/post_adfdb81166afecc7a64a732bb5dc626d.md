

q_1 = \infty
0 ------- C_0 = \mathbb{P}^1 ------- > \phi_1 z

t(\psi)       q_2 = \infty
------- C_0 = \mathbb{P}^1 ------- > \mathbf{t}(-z)

t(\psi)
 \
  \ t(\psi)
   \
    t(\psi)   q_{n+1} = \infty
     ------- 0 ------- C_0 = \mathbb{P}^1 ------- > \sum_{1 \le m \le 4} \frac{a^m}{n!} \langle \mathbf{t}(\psi)^n \frac{\phi_m}{z - \psi} \rangle_{0, n+1}^{FJRW}

D = d[0]   q_1 = \infty
. ------- C_0 = \mathbb{P}^1 ------- > \frac{z}{z - d} \prod_{0 < k \le \frac{d+1}{l}, (k) \neq (\frac{d+1}{l})} (kz)^l \phi_{d+1}

FIGURE 4. Contributions to \(\mathcal{J}(\mathbf{t}, q, z)\) when \(q = 0\) (first three) and \(\mathbf{t} = 0\) (last one).

### 3.3. Proof of the mirror theorem.

We now prove the FJRW mirror theorem.

PROOF OF THEOREM 2.2.1. It suffices to prove

(3)

\(\mathcal{J}(t, q, z) = \mathcal{J}(t + \tau, 0, z)\)

where

\(t = \sum_{1 \le m \le 4} t^m \phi_m \quad \text{and} \quad \tau = I_+(q, -z) + \phi_1 z.\)

If (3) holds, then setting \(t = 0\) recovers Theorem 2.2.1 via Proposition 3.2.1. Notice that (3) is true after setting \(q = 0\) and it is true upon restricting to non-negative powers of \(z\). Our strategy is to show that both sides of (3) satisfy the same recursion, which determines the coefficients recursively in \((d, n)\) (lexicographic ordering).

Begin with the left-hand side, and consider the equivalent integrals

(4)

\(\int_{[\overline{\mathcal{M}}_{0,1}(D, n)]^{vir}} \text{ev}_D^*(0) \cdot \text{ev}_{n+1}^*(\infty) \in H_T^*(pt) = \mathbb{Q}[z]\)

where \(\text{ev}_D^*(0)\) denotes the equivariant class where \(g^{-1}(0) \cap \text{Supp}(D) \neq \emptyset\) and \(\text{ev}_{n+1}^*(\infty)\) denotes the equivariant class where \(q_{n+1} \in g^{-1}(\infty)\). By definition, (4) is polynomial in \(z\). Therefore, if we invert \(z\) and compute the integral by localization, we obtain relations among the coefficients of negative powers of \(z\).

To exhibit how these relations can be useful, let us suppose that we are interested in computing the $q^l\tau^m \dots \phi_{\mu\nu} \phi^{\nu\rho}$-coefficient of $\mathcal{J}(t, q, z)$. Computing the integral (4) by localization, the fixed locus $\Gamma_0$ contributes $d$ times the coefficient we are interested in (there is a $dz$ from the restriction of $\text{ev}_D^*(0)$ and a $-z$ from the restriction of $\text{ev}_{n+1}^*(\infty)$). Moreover, the contribution of every other fixed locus (see Figure 3) is determined recursively because the components over 0 and $\infty$ either have degree $< d$ (and any number of special points), or degree $= d$ but with fewer special points. Thus, with the lexicographic ordering on $(d, n)$, this gives an effective recursion determining $\mathcal{J}(t, q, z)$ from $q = 0$ and the coefficients of the non-negative powers of $z$.

Inserting these relations as coefficients of the appropriate generating series, we can package them efficiently as the following statement:

(5)
$$
\left( \frac{\partial}{\partial q} \mathcal{J}(t, q, z), \frac{\partial}{\partial \tau^m} \mathcal{J}(t, q, z) \right) [z^{-k}] = 0 \quad \forall k > 0 \text{ and } 1 \le m \le 4,
$$

where the notation $(-)[z^{-k}]$ denotes the coefficient of $z^{-k}$ in the expression $(-)$. The discussion above implies that the relations (5) determine the series $\mathcal{J}(t, q, z)$ from $\mathcal{J}(t, 0, z)$ and $\mathcal{J}_\lambda(t, q, z)$. Now consider the right-hand side, where we investigate the equivariant integrals

(6)
$$
\int_{[\overline{\mathcal{M}}_{0,n}(X, m+l)]^{vir}} \left( \text{ev}_{n+2}^*(0) \frac{\partial \tau}{\partial q} \right) \cdot \text{ev}_{n+1}^*(\infty).
$$

Computing (6) by localization and packaging in the appropriate generating series as before, we find that

(7)
$$
\left( \frac{\partial}{\partial q} \mathcal{J}(t+\tau, 0, z), \frac{\partial}{\partial \tau^m} \mathcal{J}(t+\tau, 0, z) \right) [z^{-k}] = 0 \quad \forall k > 0 \text{ and } 1 \le m \le 4,
$$

and the relations (7) determine the $z^{-k}$ coefficients of $\mathcal{J}(t+\tau, 0, z)$ from $q = 0$ and the coefficients of the non-negative powers of $z$. Since the recursions (5) and (7) are identical, and they determine the series from $q = 0$ and the coefficients of the non-negative powers of $z$, then the two sides of (3) are equal. $\square$

## 4. Gromov-Witten theory of the quintic threefold

In this lecture, we introduce GW invariants of the quintic threefold and state the genus-zero GW mirror theorem. We also apply localization to provide an explicit algorithm for computing any genus-zero GW invariant of the quintic threefold.

### 4.1. GW theory of the quintic threefold.

GW invariants are a special class of intersection numbers on moduli spaces of stable maps. The closed points of the moduli space of stable maps are defined by

$$
\overline{\mathcal{M}}_{g,n}(Q, d) = \{(C; q_1, \dots, q_n; f)\} / \sim
$$

where

- $(C; q_1, \dots, q_n)$ is a pre-stable, $n$-pointed, genus-$g$ curve;
- $f: C \to Q$ is a map of degree $d \in H_2(\mathbb{P}^4) = \mathbb{Z}$; and
- this data satisfies the stability condition: $\omega_{C, \log} \otimes f^*\mathcal{O}_{\mathbb{P}^4}(3)$ is ample.

An isomorphism of two points is an isomorphism of pointed curves that commutes with the maps to \(Q\). The stability condition is equivalent to only allowing stacks with finitely-many automorphisms.

The moduli spaces \(\overline{\mathcal{M}}_{g,n}(Q,d)\) are not smooth, even as Deligne-Mumford stacks, and they may have many components of higher-than-expected dimension. It is a highly non-trivial but fundamental fact that \(\overline{\mathcal{M}}_{g,n}(Q,d)\) supports a virtual fundamental class

\(\overline{\mathcal{M}}_{g,n}(Q,d)^{\text{vir}} \in H_{2n}(\overline{\mathcal{M}}_{g,n}(Q,d)) ,\)

which was constructed in [3]. For \(\varphi_1, \dots, \varphi_n \in H^*(Q)\), GW invariants are defined by

\(\langle \varphi_1 \psi_1^{a_1} \cdots \varphi_n \psi_n^{a_n} \rangle_{g,n,d}^{GW} := \int_{[\overline{\mathcal{M}}_{g,n}(Q,d)]^{\text{vir}}} \text{ev}_1^*(\varphi_1)\psi_1^{a_1} \cdots \text{ev}_n^*(\varphi_n)\psi_n^{a_n} \in \mathbb{Q},\)

where \(\text{ev}_i : \overline{\mathcal{M}}_{g,n}(Q,d) \to Q\) evaluates the map \(f\) at the \(i\)th marked point, and \(\psi_i\) is the cotangent line class at the \(i\)th marked point on the pre-stable curve \(C\).

In order to state the genus-zero mirror theorem, we require the GW \(J\)- and \(I\)-functions. Let \(V = H^*(Q) = \mathbb{Q}\langle \phi_i \rangle\), where \(\{\phi_i\}\) is a basis of cohomology and let \(\{\phi^i\}\) denote the dual basis under the Poincaré pairing. Then for \(\mathbf{t}(z) \in V[[z]]\), the \(J\)-function is defined by

\(J(\mathbf{t}, z) := z + \mathbf{t}(-z) + \sum_{n,d,i} \frac{q^d}{n!} \left\langle \mathbf{t}(\psi)^n \frac{\phi_i}{z - \psi} \right\rangle_{0,n+1,d}^{GW} \phi^i,\)

and the \(I\)-function is defined by

\(I(q, z) := z \sum_{d \ge 0} q^d \frac{\prod_{k=1}^{5d}(5H+kz)}{\prod_{k=1}^d (H+kz)^5},\)

where \(H\) is the restriction of the hyperplane class from \(H^*(\mathbb{P}^4)\). The \(I\)-function should be expanded as a polynomial in \(H \in H^*(Q)\). Similarly to the FJRW case, we can write

\(I(q, z) = I_0(q)z + I_1(q)H + I_2(q)\frac{H^2}{z} + I_3(q)\frac{H^3}{z^3},\)

and we define

\(I_+(q, z) := I_0(q)z + I_1(q)H.\)

The mirror theorem can be stated in the following way.

### **THEOREM 4.1.1** (Givental [11]). Set

\(\tau = I_+(q, -z) + z\phi_1.\)

Then

\(J(\tau, z) = I(q, z).\)

Exactly as in the FJRW case, the dilaton equation can be used to prove that Theorem 4.1.1 is equivalent to the more standard formulation of the mirror theorem:

\(J\left(\frac{I_1(q)}{I_0(q)}\phi_2, z\right) = \frac{I(q, z)}{I_0(q)},\)

and the string and dilaton equation, along with the formula for the virtual dimension, show that the mirror theorem determines all genus-zero FJRW invariants of the quintic.

### 4.2. Computing genus-zero GW invariants.

Similarly to the FJRW setting, the general construction of the virtual class is far beyond the scope of these lectures. However, the situation greatly simplifies in genus zero. This is due to the fact that genus-zero stable maps to the quintic embedded into $\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$, which is a smooth Deligne-Mumford stack, and the push-forward of the virtual class can be described concretely as an Euler class: $i_*[\overline{\mathcal{M}}_{0,n}(Q,d)]^{vir} = [\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)] \cap e(R^0\pi_*f^*\mathcal{O}_{\mathbb{P}^4}(5))$,

where $\pi: C \to \overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$ is the universal curve and $f: C \to \mathbb{P}^4$ is the universal map. Therefore, if $\varphi_1, \dots, \varphi_n \in H^*(\mathbb{P}^4)$, the projection formula implies that

(8) $\langle \varphi_1 \psi^{a_1} \cdots \varphi_n \psi^{a_n} \rangle_{0,n,d}^{GW} = \int_{[\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)]} (ev_1^*(\varphi_1)\psi_1^{a_1} \cdots ev_n^*(\varphi_n)\psi_n^{a_n}) e(R^0\pi_*f^*\mathcal{O}_{\mathbb{P}^4}(5))$,

where we implicitly restrict $\varphi_i$ to $H^*(Q)$ in the left-hand side. Since $\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$ has an action of the torus $T = (\mathbb{C}^*)^5$, the invariants (8) can be computed by localization, and we now provide a brief overview of how this works out. These techniques are developed more generally by Graber and Pandharipande [12].

Each component of the $T$-fixed locus in $\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$ can be indexed by a decorated tree. Such a tree $\Gamma$ has vertices $V(\Gamma)$ and edges $E(\Gamma)$. Each vertex $v$ is labeled with an index $j_v \in \{0, \dots, 4\}$ and has legs indexed by $I_v \subset \{1, \dots, n\}$, and corresponds to a connected component of $f^{-1}(p_{j_v})$ containing the fixed points $\{q_i : i \in I_v\}$. Each edge $e$ is labeled with a positive integer $d_e$ and corresponds to a connected multiple cover of the corresponding $T$-invariant line in $\mathbb{P}^4$. For example, the fixed locus in Exercise 1.2.10 is indexed by the graph with two vertices labeled 0 and 1 connected by an edge labeled $d$. Figure 5 gives a more general example of a localization graph and its corresponding decorated fixed locus.

Let $i_\Gamma: F_\Gamma \hookrightarrow \overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$ denote the component of the fixed locus indexed by $\Gamma$, and let $G_{n,d}$ denote the set of all decorated graphs that index fixed loci in $\overline{\mathcal{M}}_{0,n}(\mathbb{P}^4, d)$. Then the localization theorem implies that

(8) $= \sum_{\Gamma \in G_{n,d}} \frac{1}{|\text{Aut}(\Gamma)|} \int_{F_\Gamma} \frac{i_\Gamma^*(ev_1^*(\varphi_1)\psi_1^{a_1} \cdots ev_n^*(\varphi_n)\psi_n^{a_n}) e(R^0\pi_*f^*\mathcal{O}_{\mathbb{P}^4}(5))}{e(N_{F_\Gamma})}.$

By normalizing the curves in the fixed locus $F_\Gamma$, the numerator can be computed as a product of terms coming from vertices, edges, and flags (i.e. nodes). The normal bundle has a factor of $R^0\pi_*f^*T\mathbb{P}^4$ from deforming the map $f$ which can also be computed using the normalization sequence, along with a factor from smoothing each node.

For each edge $e \in E$, let $j_e$ and $j'_e$ denote the labels on the two adjacent vertices. Let $E_v$ denote the set of edges adjacent to $v$, and let $F(\Gamma)$ denote the set of flags $\{(v,e) : e \in E_v\}$. Carefully computing the localization contributions to each fixed locus, one derives the following formula. We refer the reader to [13, Chapter 27] for a careful derivation.

### THEOREM 4.2.1. The GW invariant (8) is equal to

$\sum_{\Gamma \in G_{n,d}} \frac{1}{|\text{Aut}(\Gamma)|} \prod_{v \in V(\Gamma)} V(j_v, I_v, E_v) \prod_{e \in E(\Gamma)} E(d_e, j_e, j'_e) \prod_{(v,e) \in F(\Gamma)} F(j_e)$
