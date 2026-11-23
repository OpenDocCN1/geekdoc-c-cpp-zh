

### Proof.
Suppose not. Then \((\neg \mathcal{G}_i(\overline{x})) \in p(\overline{x})\) for all \(i \in I\). By clause (iii) of Definition 6,

\(\wedge \{ \neg \mathcal{G}_i(\overline{x}) \mid i \in I \}\) (1.2)

is deducible from \(p(\overline{x})\) via a deduction in \(A\). But then \(p(\overline{x})\) is inconsistent. \(\blacksquare\)

An \(\overline{x}\) is presented as a set \(p(\overline{x})\) of formulas whose free variables belong to \(\overline{x}\). The choice of \(\overline{x}\) matters.

For \(\overline{v}\) a subsequence of \(\overline{x}\) (\(\overline{v} \subseteq \overline{x}\)), define

\(p(\overline{v}) = \{ \mathcal{F}(\overline{v}) \mid \mathcal{F}(\overline{x}) \in p(\overline{x}) \}.\) (1.3)

### Definition 9.
Suppose \(p_1(\overline{x^1}), p_2(\overline{x^2}) \in ST\). Let \(\overline{v} = (\overline{x^1} \cap \overline{x^2})\) be the sequence of variables common to \(\overline{x^1}\) and \(\overline{x^2}\). The pair, \(p_1(\overline{x^1}), p_2(\overline{x^2})\), is said to be **coherent** iff \(p_1(\overline{v}) = p_2(\overline{v})\).

### Definition 10.
\(T\) is **type-admissible** iff \(\langle A, \overline{p} \rangle\) is \(\Sigma_1\) admissible for each coherent pair \(\overline{p}\) of types in \(ST\).

Type-admissibility is needed for the amalgamation of types during the construction of the model \(\mathcal{B}_{\alpha_i}\) in the proof of the Main Result. In some situations it can be dropped, cf. Subsections 5.2 and 5.3.

### Proposition 11.
Suppose \(T\) is amenable, consistent, complete and type-admissible. If \(p_1(\overline{x^1}), p_2(\overline{x^2})\) is a coherent pair of types, then \(p_1(\overline{x^1}) \cup p_2(\overline{x^2})\) is consistent.

### Proof.
Suppose not. Then there is a deduction in \(A\) of a contradiction from \(\mathcal{F}_1(\overline{x^1}) \wedge \mathcal{F}_2(\overline{x^2})\) for some \(\mathcal{F}_i(\overline{x^i}) \in p_i(\overline{x^i})\) (\(i=1,2\)). Let \(\overline{v}\) be \(\overline{x^1} \cap \overline{x^2}\), and \(\overline{u^i}\) be \(\overline{x^i} - \overline{v}\). Then

\(\exists \overline{u^1} \mathcal{F}_1(\overline{u^1}, \overline{v}) \wedge \exists \overline{u^2} \mathcal{F}_2(\overline{u^2}, \overline{v})\) (1.4)

yields a contradiction. But the coherence of \(p_1\) and \(p_2\) implies formula (1.4) belongs to \(p_1(\overline{x^1})\). \(\blacksquare\)

### Notation 12.
Let \(\overline{x^1} \cup \overline{x^2}\) denote a sequence of distinct free variables, every one of which occurs in \(\overline{x^1}\) or \(\overline{x^2}\).

### Definition 13.
\(T\) is **type-complete** iff:

Suppose \(p_1(\overline{x^1}), p_2(\overline{x^2}) \in ST\) and

\(\{ \exists \overline{y} \mathcal{G}(\overline{x^1} \cup \overline{x^2}, y) \} \cup p_1(\overline{x^1}) \cup p_2(\overline{x^2})\) (1.5)

is consistent. Then there exists an \(r(x^1 \cup x^2, y) \in ST\) such that \(\mathcal{G}(x^1 \cup x^2, y) \in r(x^1 \cup x^2, y)\) and

\(p_1(x^1), p_2(x^2) \subseteq r(x^1 \cup x^2, y).\) (1.6)

Every consistent, complete theory contained in a countable fragment of \(\mathcal{L}_{\omega_1, \omega}\) is type-complete. In the uncountable case a type-complete theory has advantages similar to those of an atomic theory, cf. Subsection 5.2.

### Proposition 14.
Suppose \(T\) is amenable, consistent, complete, type-admissible and type-complete. If \(p_1(x^1) \cup p_2(x^2)\) is consistent, then there exists an \(r(x^1 \cup x^2) \in ST\) such that \(p_1(x^1), p_2(x^2) \subseteq r(x^1 \cup x^2)\).

### Proof.
An instance of type-completeness with

\([(x^1 \cup x^2 = x^1 \cup x^2)] \wedge (y = y)\) (1.7)

as \(\mathcal{G}(x^1 \cup x^2, y)\). \(\blacksquare\)

### Definition 15.
\(T\) is **degenerate** iff \(T\) has a countable, \(\omega\)-homogeneous model that realizes every type in \(ST\).

## Main Result (MR).
If \(T\) is amenable, consistent, complete, type-complete, type-admissible, and not degenerate, then \(T\) has a model \(\mathcal{B}\) of cardinality \(\omega_1\).

## MR+.
In addition: if \(X \subseteq ST\) and \(card(X) = \omega_1\), then \(\mathcal{B}\) can be made to realize all the types in \(X\).

The proof of MR given below, after a minor adjustment in Subsection 5.2, yields an atomic model when \(T\) is atomic; in that case the assumptions of amenability, type-completeness and type-admissibility can be dropped.

Let \(\mathcal{B}_{\omega_1}\) be the model whose existence is claimed in the main result. The structure \(\mathcal{B}_{\omega_1}\) is a Henkin-style model that is the limit of a chain of countable partial Henkin models, \(\mathcal{B}_\gamma\) (\(\gamma < \omega_1\)). \(\mathcal{B}_\gamma\) is said to be "partial," because it is the result of a Henkin-type construction \(C_\gamma\) of length \(\omega\) carried out on a countable set of formulas that may lack the subformula property. The construction \(C_\gamma\) builds a partial model of \(T_\gamma\), the intersection of \(T\) with a countable \(\Sigma_1\) hull \(H_\gamma\). The theory \(T_\gamma\) may have a sentence \(\mathcal{G}\) of uncountable length; consequently \(\mathcal{G}\) will be declared true by \(C_\gamma\), but if \(\mathcal{G}\) has an existential subsentence not in \(H_\gamma\), then that subsentence will not be assigned an existential witness by \(C_\gamma\). On the other hand each n-tuple of Henkin constants of \(\mathcal{B}_\gamma\) is assigned to some n-type of \(T\). The hull \(H_\gamma\) ensures that \(T_\gamma\) is a good approximation of \(T\), an approximation that gets better as \(\gamma\) increases. The embeddability of \(\mathcal{B}_\gamma\) in \(\mathcal{B}_{\gamma+1}\) results from a property of \(\mathcal{B}_{\gamma+1}\) akin to \(\omega\)-saturation.

## 2. \(\Sigma_1\) Substructures

Let \(H\) be a \(\Sigma_1\) substructure of the universe \(V\) (\(H \preceq_1 V\)) such that the cardinality of \(H\) is \(\omega_1\), \(A \subseteq H\), and \(A, T, ST \in H\). Define

\(ST_H = ST \cap H.\) (2.1)

### Proposition 16.
If \(ST_H\) is countable, then \(ST_H = ST\).

### Proof.
Suppose \(ST\) is uncountable. In \(H\) there is a one-one map of \(A\) into \(ST\). But then \(ST_H\) is uncountable since \(A \subseteq H\). Thus \(ST\) is countable. In \(H\) there is a map of \(\omega\) onto \(ST\), so \(ST \subseteq H\).

### Proposition 17.
There exists a chain \(H_\gamma\) (\(\gamma < \omega_1\)) of countable structures such that

\(A, T \in H_0, \quad (2.2)\)
\(H_\gamma \preceq_1 H_{\gamma+1} \quad (\gamma < \omega_1), \quad (2.3)\)
\(H_\lambda = \cup \{ H_\gamma \mid \gamma < \lambda \} \quad (limit \lambda < \omega_1), \quad (2.4)\)
\(H = \cup \{ H_\gamma \mid \gamma < \omega_1 \}. \quad (2.5)\)

## 3. Akin to \(\omega\)-Saturation

For \(\gamma < \omega_1\), define

\(\mathcal{L}_{\gamma, \omega} = \mathcal{L}_{A, \omega} \cap H_\gamma, \quad (3.1)\)
\(T_\gamma = T \cap H_\gamma, \quad (3.2)\)
\(ST_\gamma = ST_H \cap H_\gamma. \quad (3.3)\)

Then \(\mathcal{L}_{A, \omega}\) is \(\cup \{ \mathcal{L}_{\gamma, \omega} \mid \gamma < \omega_1 \}\), \(T\) is \(\cup \{ T_\gamma \mid \gamma < \omega_1 \}\), and \(ST_H\) is \(\cup \{ ST_\gamma \mid \gamma < \omega_1 \}\).

Fix \(\gamma < \omega_1\). From an intuitive point of view, the structure \(\mathcal{B}_\gamma\) is the result of building a countable \(\omega\)-homogeneous structure that realizes all the types in \(ST_\gamma\) and no others. Note that \(ST_\gamma \subseteq ST\).

### Construction of \(\mathcal{B}_\gamma\).
Fix \(s < \omega\). Prior to stage \(s\) of the construction, a sequence \(\overline{c^{\gamma s}}\) of distinct individual constants \(c_1^{\gamma s}, \dots, c_s^{\gamma s}\) was developed (\(\overline{c^{\gamma 0}}\) is null). A type \(r_{\gamma s}(\overline{x^{\gamma s}}) \in ST_\gamma\) was assigned to \(\overline{c^{\gamma s}}\); thus \(\overline{x^{\gamma s}}\) denotes \(x_1^{\gamma}, \dots, x_s^{\gamma}\), and the result of the construction prior to stage \(s\) is the set of sentences \(r_{\gamma, s}(\overline{c^{\gamma, s}})\) (\(r_{\gamma, 0}\) is \(T\)). Suppose \(\overline{v}\) is a subsequence of \(\overline{x^{\gamma, s}}\) and \(\overline{d}\) is a subsequence of \(\overline{c^{\gamma, s}}\) that realizes \(r_{\gamma, s}(\overline{v})\); i.e. \(r_{\gamma, s}(\overline{d}) \subseteq r_{\gamma, s}(\overline{c^{\gamma, s}})\). Let \(y\) be a variable not occurring in \(\overline{x^{\gamma, s}}\).

### Case I (existential witnesses).
Suppose \(\mathcal{G}(\overline{v}, y) \in \mathcal{L}_{\gamma, \omega}\) and

\(\exists y \mathcal{G}(\overline{d}, y) \in r_{\gamma, s}(\overline{d}).\) (3.4)

Then \(\{\exists y \mathcal{G}(\overline{v}, y)\} \cup r_{\gamma, s}(\overline{v})\) is consistent. By the type-completeness of \(T\), there is an \(r(\overline{v}, y) \in ST\) such that

\(\mathcal{G}(\overline{v}, y) \in r(\overline{v}, y) \text{ and } r_{\gamma, s}(\overline{v}) \subseteq r(\overline{v}, y).\) (3.5)

By Propositions 11 and 14 there is an \(r'(\overline{x^{\gamma, s}}, y) \in ST\) such that \(r_{\gamma, s}(\overline{x^{\gamma, s}}), r(\overline{v}, y) \subseteq r'(\overline{x^{\gamma, s}}, y)\). And \(r'(\overline{x^{\gamma, s}}, y)\) can be taken from \(ST_\gamma\), since \(H_\gamma \triangleleft H \triangleleft_1 V\).

Let \(e\) be an individual constant not occurring in \(\overline{c^{\gamma, s}}\) or in \(\mathcal{L}\) or in \(\mathcal{B}_\delta\) for any \(\delta < \gamma\). Define:

\(c_{s+1}^\gamma = e;\) (3.6)

\(\overline{c^{\gamma, s+1}}\) is the sequence \(\overline{c^{\gamma, s}}, c_{s+1}^\gamma;\) (3.7)

\(r_{\gamma, s+1}(\overline{x^{\gamma, s+1}}) = r'(\overline{x^{\gamma, s}}, y).\) (3.8)

The result of the construction at the end of stage \(s\) is the set of sentences \(r_{\gamma, s+1}(\overline{c^{\gamma, s+1}})\). And \(\mathcal{G}(\overline{d}, c_{s+1}^\gamma) \in r_{\gamma, s+1}(\overline{c^{\gamma, s+1}})\).

### Case 2 (homogeneity and universality).
Suppose \(q(\overline{v}, y) \in ST_\gamma\) and \(r_{\gamma, s}(\overline{v}) \subseteq q(\overline{v}, y)\). As in Case 1, the type-completeness of \(T\) implies there is an \(r'(\overline{x^{\gamma, s}}, y) \in ST\) such that

\(r_{\gamma, s}(\overline{x^{\gamma, s}}), q(\overline{v}, y) \subseteq r'(\overline{x^{\gamma, s}}, y).\) (3.9)

Let \(e\) and \(r_{\gamma, s+1}(\overline{x^{\gamma, s+1}})\) be as in Case 1. Then \(\overline{d}_e\) realizes \(q(\overline{v}, y)\) and the result of the construction at the end of stage \(s\) is \(r_{\gamma, s+1}(\overline{c^{\gamma, s}}, e)\).

### Define

\(\mathcal{B}_\gamma = \bigcup \{r_{\gamma, s}(\overline{c^{\gamma, s}}) \mid s < \omega\}\) (3.10)

\(c^\gamma\) is \(c_1^\gamma, c_2^\gamma, c_3^\gamma, \dots (s < \omega).\) (3.11)

The universe of \(\mathcal{B}_\gamma\) is \(c^\gamma\). Let \(\overline{d}\) denote an \(n\)-tuple of \(\mathcal{B}_\gamma\) (\(n \ge 0\)).

### Proposition 18.
\((i) \mathcal{B}_\gamma\) is a set of sentences of the form \(\mathcal{F}(\overline{d})\), where \(\mathcal{F}(\overline{x})\) is a formula of \(\mathcal{L}_{\gamma, \omega}\) and \(\overline{d}\) is a subsequence of \(c^\gamma\). Every sentence of this form, or its negation, belongs to \(\mathcal{B}_\gamma\).

