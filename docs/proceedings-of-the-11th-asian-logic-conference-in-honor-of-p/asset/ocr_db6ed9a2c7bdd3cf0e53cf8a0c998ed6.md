**Definition 20.** $\mathcal{B}_{\omega_1}$ is the direct limit of $\{B_\gamma, m_{\gamma\delta} \mid \gamma < \delta < \lambda < \omega_1\}$.

**Lemma 21.** (i) $\mathcal{B}_{\omega_1}$ is finitarily consistent; i.e. no deduction from $\mathcal{B}_{\omega_1}$ of finite length yields a contradiction. (ii) If a disjunction belongs to $\mathcal{B}_{\omega_1}$, then some term of the disjunction belongs to $\mathcal{B}_{\omega_1}$. (iii) $\mathcal{B}_{\omega_1}$ has existential witnesses. (iv) (completeness) Suppose $\mathcal{F}(\bar{x})$ belongs to $\mathcal{L}_{\omega, \omega}$ and $\bar{d}$ is a sequence of individual constants of $\mathcal{B}_{\omega_1}$, constants of the form $m_{\gamma, \omega_1}(c)$; then $\mathcal{F}(\bar{d})$, or its negation, belongs to $\mathcal{B}_{\omega_1}$. (v) Let $\mathcal{B}_{\omega_1}$ ambiguously denote the Henkin-style model defined by the sentences of $\mathcal{B}_{\omega_1}$. Then $\mathcal{B}_{\omega_1}$ is $\omega$-homogeneous and the set of types realized in $\mathcal{B}_{\omega_1}$ is $ST_H$. (vi) $\mathcal{B}_{\omega_1}$ has cardinality $\omega_1$.

**Proof.** Assertions (i)-(iv) follow from Proposition 18. A Henkin-style model is determined by $\mathcal{B}_{\omega_1}$ as in first order logic thanks to (i)-(iv). Suppose $\mathcal{B}_{\omega_1}$ is countable. Hence $\mathcal{B}_{\omega_1} = \mathcal{B}_{\gamma_0}$ for some countable $\gamma_0$. Then $ST_H$ is countable by Lemma 21(iii), hence $ST_H = ST$ by Proposition 16, and so $T$ is degenerate. $\blacksquare$

**MR+.** In addition: if $X \subseteq ST$ and $card(X) = \omega_1$, then $\mathcal{B}$ can be made to realize all the types in $X$.

**Proof.** A slight modification of Sections 2 and 3. Let $H^X$ be a $\Sigma_1$ substructure of $V$ such that $card(H^X) = \omega_1; X, A \subseteq H^X$; and $X, A, T, ST \in H^X$. Define

```
$$ST_H^X = (ST \cap H^X).$$ (4.6)
```

There exists a chain $H_\gamma^X (\gamma < \omega_1)$ of countable structures such that

```
$$X, A, T \in H_0^X,$$ (4.7)
$$H_\gamma^X \preceq_1 H_{\gamma+1}^X,$$ (4.8)
$$H_\lambda^X = \cup \{H_\gamma^X \mid \gamma < \lambda\} (limit \lambda),$$ (4.9)
$$H^X = \cup \{H_\gamma^X \mid \gamma < \omega_1\}.$$ (4.10)
```

Define $ST_\gamma^X = ST_H^X \cap H_\gamma^X (\gamma < \omega_1)$. Then $ST_H^X = \cup \{ST_\gamma^X \mid \gamma < \omega_1\}$. Now proceed as in Section 3. The set of types realized in $\mathcal{B}_\gamma$ will be $ST_\gamma^X$. $\blacksquare$