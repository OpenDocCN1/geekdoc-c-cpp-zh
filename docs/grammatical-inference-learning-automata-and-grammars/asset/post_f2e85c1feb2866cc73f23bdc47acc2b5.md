
Definition 15.3.1 (Pure grammars) A pure grammar $G = (\Sigma, R, u)$ is a triple where $\Sigma$ is an alphabet, $R \subset \Sigma \times \Sigma^*$ is the set of rules and $u$ is a string from $\Sigma^*$ called the axiom.

Derivation is expressed as in usual context-free grammars. The only difference is that the set of variables and the set of terminal symbols coincide.

Example 15.3.1 Let $G = (\Sigma, R, b)$ with $\Sigma = \{a, b\}$, $R = \{b \to abb\}$ and the axiom is $b$. The smallest strings in $L(G)$ are $b, abb, aabbb, aababb$. It is easy to see that $L(G)$ is the Lukasziewicz language.

The fact that there is only one alphabet means that in the long term, the different strings involved in a derivation will appear in the sample. This (avoiding the curse of expansiveness) allows learning pure grammars to become feasible, even from text. Some restrictions to the class of grammars nevertheless have to be added in order to obtain stronger results, like those involving polynomial bounds.

Definition 15.3.2 A pure grammar $G = (\Sigma, R, u)$ is **monogenic** if $u \xRightarrow{*} w \to w'$ means that there are unique strings $v_1$ and $v_2$ such that $w = v_1 x v_2, w' = v_1 y v_2$ and $(x, y) \in R$.

A pure grammar $G$ is **deterministic** if iff_def for each symbol $a$ in $\Sigma$ there is at most one production with $a$ on the left-hand side.

A pure grammar $G$ is **k-uniform** if iff_def all rules $(l, r)$ in $R$ have $|r| = k$.

A language is pure if there is a pure grammar that generates it. It is deterministic if there is a pure deterministic grammar that generates it. And it is k-uniform if there is a pure k-uniform grammar that generates it.

Let us denote, for an alphabet $\Sigma$, by $\text{PURE}(\Sigma)$, $\text{PURE-DET}(\Sigma)$ and $\text{PURE-k-UNIFORM}(\Sigma)$ the classes respectively of pure, pure deterministic and k-uniform languages over $\Sigma$.

Example 15.3.2 The Lukasziewicz language, if we consider the pure grammar with the unique rule $b \to abb$, is clearly monogenic and deterministic. It also is 3-uniform, trivially.

Theorem 15.3.1 The class $\text{PURE}(\Sigma)$ of all pure languages over the alphabet $\Sigma$ is not identifiable in the limit from text.

Proof. It is easy to notice that with any non-empty finite language $L$ over $\Sigma$ we can associate a pure grammar of the form $G = (\Sigma \cup \{a\}, R, a)$, with as many rules $(a, w)$ as there are strings $w$ in $L$. Notice that symbol $a$ does not belong to $\Sigma$. In this case we have $L = L(G) \setminus \{a\}$. And since one can also generate infinite languages, the theorem follows easily using Gold’s results (Theorem 7.2.3, page 151).

Theorem 15.3.2 The class $\text{PURE-k-UNIFORM}(\Sigma)$ of all k-uniform pure languages over the alphabet $\Sigma$ is identifiable in the limit from text.

Proof. We provide a non-constructive proof. Finding the axiom is easy (the smallest string) and so is finding the k (i.e. by looking at the differences between the lengths of the strings). Then since the number of possible rules is finite, the class therefore has finite thickness and is learnable from text.

The above result does not directly give us an algorithm for learning (such an algorithm is to be built in Exercise 15.9). To give a flavour of the type of algorithms involved in this setting, let us run an intuitive version of the intended algorithm. Given a learning sample S+, we can build a pure grammar as follows:

Suppose the learning data are {a,bab, cac, bccaccb, cbcacbcb}. The axiom is found immediately and is a since it is the shortest string. k is necessarily 3. Then bab is chosen and is obtained from the axiom by applying the rule a → bab. The sample is simplified and is now {cac, bccaccb, cbcacbcb}. The rule a → cac is invented to cope with cac. The set of rules is now capable of generating the entire sample.

## 15.4 Reducing rewriting systems

An alternative to using context-free grammars, which are naturally expanding (starting with the axiom), is to use reducing rewriting systems. The idea is that the rewriting system should eventually halt, so, in some sense, the left-hand sides of the rules should be larger than the right-hand sides. With just the length, this is not too difficult, but the class of languages is then of little interest.

In order to study a class containing all the regular languages, but also some others, we introduce delimited string-rewriting systems (SRS). This class, since it contains all the regular languages, will require more than text to be learnable. We therefore study the learnability of this class from an informant.

The rules of delimited string-rewriting systems allow us to replace substrings in strings. There are variants where variables are allowed, but these usually give rise to extremely powerful classes of languages, so for grammatical inference purposes we concentrate on simple variable free rewriting systems.

### 15.4.1 Strings, terms and rewriting systems

Let us introduce two new symbols $ and £ that do not belong to the alphabet Σ and will respectively mark the beginning and the end of each string. The languages we are concerned with are thus subsets of Σ*£. As for the rewrite rules, they will be made of pairs of terms partially marked: a term is a string over alphabet {$, £} ∪ Σ. Such strings have the restriction that the symbol $ may only appear in first position whereas symbol £ may only appear in last position. Each term therefore belongs to ($ + Σ) Σ* (£ + λ). We denote this set by T(Σ).

Formally, T(Σ) = $ Σ* £ ∪ $ Σ* ∪ Σ* £ ∪ Σ* = ($ + λ) Σ* (£ + λ).

The forms of the terms will constrain their use either to the beginning, or to the end, or to the middle, or even to the string taken as a whole.

Terms in \(\mathbf{T}(\Sigma)\) can be of one of the following types:

- (Type 1.) \(w \in \Sigma^*\) (used to denote substrings) or
- (Type 2.) \(w \in \$\Sigma^*\) (used to denote prefixes) or
- (Type 3.) \(w \in \Sigma^*£\) (used to denote suffixes) or
- (Type 4.) \(w \in \$\Sigma^*£\) (used to denote whole strings).

Given a string \(w\) in \(\mathbf{T}(\Sigma)\), the *root* of \(w\) is the string \(\$^{-1} w \$^{-1}\), \(\$^{-1} w\), \(w \$^{-1}\) and \(w\), respectively.

We define a specific order relation over \(\mathbf{T}(\Sigma)\):

```
u <_{DSRS} v iff_{def} |u| <_{lex-length} |v| \lor [root(u) = root(v) \land type(u) < type(v)]
```

Example 15.4.1 \(\Sigma = \{a, b\}\). Then \(ab\), \(\$aa\), \(ab£\) and \(\$aaab£\) are terms (elements of \(\mathbf{T}(\Sigma)\), of respective types 1, 2, 3 and 4). The root of both \(\$aaab£\) and \(aaab£\) is aab.

Finally, we have \(ab <_{DSRS} \$ab <_{DSRS} ab£ <_{DSRS} \$ab£ <_{DSRS} ba\).

We can now define the rewriting systems we are considering:

### Definition 15.4.1 (Delimited string-rewriting system)

- A rewrite rule \(\rho\) is an ordered pair of terms \(\rho = (l, r)\), generally written as \(\rho = l \rightarrow r\). \(l\) is called the left-hand side of \(R\) and \(r\) its right-hand side.
- We say that \(\rho = l \rightarrow r\) is a delimited rewrite rule iff_def \(l\) and \(r\) are of the same type.
- By a delimited string-rewriting system (DSRS), we mean any finite set \(\mathcal{R}\) of delimited rewrite rules.

The order <_{DSRS} extends to rules: \((l_1, r_1) <_{DSRS} (l_2, r_2) iff_{def} l_1 <_{DSRS} l_2 \lor [l_1 = l_2 \land r_1 <_{DSRS} r_2]\).

A system is deterministic iff_def no two rules share a common left-hand side.

Given a system \(\mathcal{R}\) and a string \(w\), there may be several rules that seem to be applicable upon \(w\). Nevertheless only one rule is eligible. This is the rule having the smallest left-hand side, for the order <_{DSRS}. Formally, a rule \(\rho = l \rightarrow r\) is eligible for string \(w\) if

```
\exists u, v \in \mathbf{T}(\Sigma) : w = u l v
\forall u' v' : \exists \rho' = l' \rightarrow r', l' <_{DSRS} l
```

One should note that the same rule might be eligible in different places. We systematically privilege the leftmost position.

Example 15.4.2 With system (\(ab \vdash \lambda; ba \vdash \lambda\); \(\$£\)), if we consider string \(\$ababbaba£\), both \(ab \vdash \lambda\) and \(ba \vdash \lambda\) can be used, and each in various positions. The eligible rule is the first and it must be used in the leftmost position, therefore:

```
\$ababbaba£ \vdash \$abbaba£
```
