(see [3, 12] for details). The main theorem in [12] states that

```
$$ [Q_g^\epsilon(Q,d)]^{vir} = (-1)^{\chi(\mathbb{R}^{g+g^\epsilon})}[Q_g^\epsilon(V //_\theta G,d)]_{loc}^{vir} $$
```

where \(\pi : \mathbf{C} \to Q_g^\epsilon(Q,d)\) is a universal curve; \(\mathfrak{P} \to \mathfrak{C}\) is a universal G-bundle; \(\mathcal{E} := (\mathfrak{P} \times_\mathfrak{C} \mathbf{V})/G\); and \(\chi(-)\) denotes an Euler characteristic.

REMARK 4.3. In [5], Chang and M.-L. Li proved Theorem 4.1 for c = 1 and for \(\epsilon\)-stable quasimaps. They mentioned that their method can work for all c.

REMARK 4.4. In [3], Chang and J. Li proved the following: let Q be a quintic threefold in \(\mathbb{P}^4\). Then, for d > 0,

```
$$ (4.1) \quad \text{deg}[\overline{\mathcal{M}}_{g,0}(Q,d)]^{vir} = (-1)^{1-g+5d}\text{deg}[\overline{\mathcal{M}}_{g,0}(\mathbb{P}^4,d)^P]^{vir} $$
```

in \(H_0(\overline{\mathcal{M}}_{g,0}(Q,d);\mathbb{Q}) \cong \mathbb{Q}\) where \(\text{deg} : A_0(\overline{\mathcal{M}}_{g,0}(Q,d))_\mathbb{Q} \to H_0(\overline{\mathcal{M}}_{g,0}(Q,d);\mathbb{Q})\) is a cycle map. In [4], Chang and J. Li proved Zinger's theorem in [16, 17] algebraically using (4.1). Zinger's theorem played a crucial role for studying genus one mirror symmetry for quintic threefolds (see [16]).

In [10], Guo, Janda and Ruan studied genus 2 (and 3) Gromov-Witten invariants for quintic threefold Q using the following fact:

```
$$ \text{deg}[Q_{g,0}^\epsilon(Q,d)]^{vir} = (-1)^{1-g+5d}\text{deg}[Q_{g,0}^\epsilon(\mathbb{P}^4,d)^P]^{vir}, $$
```

which is implied by Theorem 4.1.

As explained in Section 1, Theorem 4.1 gave a justification of how the gauged linear sigma model can be a framework for studying Gromov-Witten theory which is an implication of studying Landau-Ginzburg & Calabi-Yau correspondence, etc.

# 4.2. Idea of Theorem 4.1.

The remaining of the paper is a technical part of [12, Section 3]. Here, we introduce only a short strategy. On (a certain open substack of) \(\mathfrak{B}ur_{\mathbb{C}^*}^g\), we can find 2-term presentations of locally free sheaves

```
$$ \mathbb{R}\pi_*(\mathbb{C}^{\oplus n+1}) = [A \to B], \mathbb{R}\pi_*(\mathbb{C} \otimes \mathcal{L}^{\otimes i}) = [Q \to P^\vee]. $$
```

Hence it induces \(\mathbb{R}\pi_*(\mathbb{C} \otimes \mathcal{L}^{\otimes -i} \otimes \omega_C) = [P \to Q^\vee]\).

For simple notation, let \(\mathfrak{B} := \mathfrak{B}ur_{\mathbb{C}^*}^g\). For a vector bundle \(S\), we denote \(|S| = \text{tot}S\) the total space of \(S\).

STEP 1. Consider a (smooth) space \(U := |A| \times_{\mathbb{C}^*} |P| \times_{\mathbb{Q}} |Q| \times \mathbb{A}^1\) and a vector bundle \(F' := B \otimes Q^\vee \otimes Q|_U\) over \(U\). We can construct a section \(\beta : \mathcal{O}_U \to F'\) such that

```
$$ Z(\beta)|_\lambda \cong \begin{cases} \overline{\mathcal{M}}_{g,k}(\mathbb{P}^d,d)^P & \text{if } 0 \neq \lambda \in \mathbb{A}^1 \\ \overline{\mathcal{M}}_{g,k}(Q,d) \times_{\mathbb{X}} |P| \times_{\mathbb{Q}} |\mathbb{Q}| & \text{if } 0 = \lambda, \end{cases} $$
```

(We omit the details of \(\beta\)). Let \(M := Z(\beta)\), \(F := F'|_M\), and \(Y := C_M U \subset |F|\).

STEP 2. We can construct a cosection \(\sigma : F \to \mathcal{O}_M\) such that \(p^*\sigma \circ t_P = 0\) on \(Y\), where \(p : |F| \to M\) is a projection and \(Z(\sigma) \cong \overline{\mathcal{M}}_{g,k}(Q,d) \times \mathbb{A}^1\). (We omit the details of \(\sigma\)). Let \(X := Z(\sigma)\). Consider the following class

```
$$ \text{td}(F|_X) \cdot \text{ch}_X^\lambda((p^*\sigma,t_F)_!)[Y] \in A_*(X)_\mathbb{Q}. $$
```

The construction in [12] implies

```
$$ (4.2) \quad \lambda^!(\text{td}(F|_X) \cdot \text{ch}_X^\lambda((p^*\sigma,t_F)_!)[Y]) = [\overline{\mathcal{M}}_{g,k}(\mathbb{P}^d,d)^P]_\sigma^{vir} \in A_*(\overline{\mathcal{M}}_{g,k}(Q,d))_\mathbb{Q} $$
```