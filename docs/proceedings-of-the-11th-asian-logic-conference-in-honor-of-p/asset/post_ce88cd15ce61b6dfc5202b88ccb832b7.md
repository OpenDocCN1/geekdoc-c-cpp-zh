
**Consequence 5.14** Let $K$ be a class of atomic models. $\aleph_1$-categoricity of $K$ is absolute between models of set theory that satisfy either of the following conditions.

- 1. $K$ has arbitrarily large members and $K$ has amalgamation in $\aleph_0$, or
- 2. $2^{\aleph_0} < 2^{\aleph_1}$.

**Proof.** Each hypothesis implies the characterization in Lemma 5.12. $\square_{5.15}$

Note, the hypothesis of condition 1) is absolute. It seems unlikely that $\aleph_1$-categoricity implies the existence of arbitrarily large models in $K$; but no counterexample has yet been constructed. The use of the continuum hypothesis is central to current proofs that $\aleph_1$-categoricity implies amalgamation and $\omega$-stability. For general AEC, Example 3.13 shows ZFC does not imply the assertion A): $\aleph_1$-categoricity implies amalgamation in $\aleph_0$ and $\omega$-stability. But [FK0x] have shown (employing standard forcings) that for each AEC $K$ that fails amalgamation in $\aleph_0$, there is a model of set theory such that in that model $2^{\aleph_0} = 2^{\aleph_1}$, $K$ continues to fail amalgamation in $\aleph_0$, and $K$ has $2^{\aleph_1}$ models in $\aleph_1$. So assertion A) does not imply CH.

**Consequence 5.15** Let $K$ be a class of atomic models. Categoricity in all cardinals is absolute between models of set theory that satisfy the VWGCH.

**Proof.** Under VWGCH, categoricity in all powers is equivalent to the $\Pi^1_1$-condition: excellence with no two cardinal models. $\square_{5.15}$

**Theorem 5.16** Each of the properties that a complete sentence of $L_{\omega_1, \omega}$ is $\omega$-stable, excellent, or has no two-cardinal models is $\Sigma^1_2$.

**Proof.** Let $Q(T)$ denote any of the conditions above as a property of the first order theory $T$ in a vocabulary $\tau^*$. Now write the following properties of the complete sentence $\phi$ in vocabulary $\tau$.

- 1. $\phi$ is a complete sentence.
- 2. There exists a $\tau^* \supseteq \tau$ and $\tau^*$ theory $T$ satisfying the following.
  - (a) $T$ is a complete theory that has an atomic model.
  - (b) The reduct to $\tau$ of any atomic model of $T$ satisfies $\phi$.
  - (c) There is a model \( M \) of \( \phi \) and there exists an expansion of \( M \) to an atomic model of \( T \).
  - (d) \( Q(T) \).

**Proof.** We know condition 1) is \( \Pi^1_1 \). Condition 2) is an existential function quantifier followed by conditions which are at worst \( \Pi^1_1 \).

So, as far as we know the conditions on sentences of \( L_{\omega_1, \omega} \) are more complicated than those for atomic classes and the application of Harrison's lemma\(^8\) was needed to obtain absoluteness of these conditions for sentences of \( L_{\omega_1, \omega} \).

## 6. Complexity

We prove the following claim. This result was developed in conversation with Martin Koerwien and Sy Friedman at the CRM Barcelona and benefited from further discussion with Dave Marker.

**Claim 6.1** The class of countable models whose automorphism groups admit a complete left invariant metric is \( \Pi^1_1 \) but not \( \Sigma^1_1 \).

Our proof is by propositional logic from known results of Gao [Gao96] and Deissler [Dei77].

**Definition 6.2** A countable model is minimal (equivalently non-extendible) if it has no proper \( L_{\omega_1, \omega} \)-elementary submodel.

We showed in Lemma 5.2 that the class of atomic structures is Borel. The following claim is an easy back and forth.

**Claim 6.3** If \( M \) is atomic, \( \tau \)-elementary submodel is the same as \( L_{\omega_1, \omega}(\tau) \)-elementary submodel.

Claim 6.3 shows an atomic model is minimal iff it is minimal in first order logic. Note that the class of first order minimal models is obviously \( \Pi^1_1 \). Now if the class of minimal models were Borel, it would follow that the class of minimal atomic (equal first order minimal prime) models is also Borel. But Corollary 2.6 of Deissler [Dei77] asserts for first order theories:

**Lemma 6.4 (Deissler)** There is a countable relational vocabulary \( \tau \) such that the class of minimal prime models for \( \tau \) is not \( \Sigma^1_1 \).

8. Grossberg has pointed out that by suitably modifying the rank for \( \omega \)-stable atomic classes the result could be given a direct model theoretic proof. This is slightly tricky because this rank will only be defined on some atomic sets.

Gao [Gao96] characterized non-extendible models in terms of metrics on their automorphism group.

### Lemma 6.5 (Gao). The following are equivalent:

- 1. Aut(M) admits a compatible left-invariant complete metric.
- 2. There is no $L_{\omega_1, \omega}$-elementary embedding from M into itself which is not onto.

So we can transfer to the characterization of automorphism groups and prove Claim 6.1.

Gao pointed out to me that Malicki [Mal10] recently proved a related result: the class of Polish groups with a complete left invariant metric is $\Pi^1_1$ but not $\Sigma^1_1$. We now analyze the connection between the two results and show the properties studied are Borel equivalent. This observation was made jointly with Christian Rosendal.

Recall that $S_\infty$ is a Borel subspace of $N^N$. $\mathbb{S}(G(S_\infty))$ denotes the collection of closed subgroups of $S_\infty$. It is contained in $\mathbb{F}$, the hyperspace of closed subsets of $S_\infty$. $\mathbb{F}$ is a standard Borel space with the Effros-Borel structure generated by

\{F \in \mathbb{F} : F \cap U \neq \emptyset\}

for some open $U \subset S_\infty$. Proposition 1 of [Mal10] implies that with this topology $\mathbb{S}(G(S_\infty))$ is a standard Borel space.

### Claim 6.6. The map A taking M to AutM mapping the standard Borel space of countable atomic models into $\mathbb{S}(G(S_\infty))$ is Borel.

**Proof.** We have to show that for any basic open set $X \in \mathbb{S}(G(S_\infty))$, $A^{-1}(X)$ is a Borel subset of $\mathcal{A}$. That is, that for fixed open $U$, if $X$ is the set of $F$ with $F \cap U \neq \emptyset$, the inverse image of $X$ is Borel in the space of atomic models.

Say $U$ is all permutations mapping $a$ to $b$ where $a, b \in N^n$. Now there is a $g \in aut(M)$ mapping $a$ to $b$ if and only if $a$ and $b$ realize the same type in $M$ if and only if they satisfy the same formulas over the empty set, which is a Borel condition. We have shown.

### Corollary 6.7 The class of Polish groups with a complete left invariant metric is $\Pi^1_1$ but not $\Sigma^1_1$.

Conversely, we want to reduce the CLI groups to the class of minimal atomic models. The reduction is a map $B$ from a group $G$ acting on $N$ to a structure $M$ on $N$ with $aut(M) = G$. This is easily done by mapping $G$ to a structure with universe $N$ which has a predicate for each orbit of $G$ on $N^n$. Deissler also uses a vocabulary with infinitely many n-ary predicates for each n so the vocabulary is in fact the same for both directions of reduction.

## 7. Conclusion

The spectrum problem for first order theories motivated many technical developments that eventually had significant algebraic consequences. A similar possibility for application of infinitary logic to algebraic problems is suggested by Zilber’s program [Zil06, Zil04]. But the basic development is far more difficult and less advanced. The notion of excellence provides one useful context. And others are being developed under the guise of abstract elementary classes and metric abstract elementary classes. But while first order stability theory is developed in ZFC, the current development of the model theory of \(L_{\omega_1, \omega}\) uses a (rather weak) extension of set theory: the VWGCH. This raises both model theoretic and set theoretic questions. The proof of the “one completely general result”, Theorem 2.4, is a fundamentally combinatorial argument using no sophisticated model theoretic lemmas. The current proof uses \(2^\lambda < 2^{\lambda^+}\). Can this hypothesis be removed? Like first order logic such fundamental definitions of \(L_{\omega_1, \omega}\) as satisfaction, \(\omega\)-stability, and excellence are absolute. And in fact the complexity of their description can often be computed. But while \(\aleph_1\)-categoricity is seen (by a model theoretic argument) to be absolute in the first order case, this issue remains open for \(L_{\omega_1, \omega}\).

We have also investigated the complexity of various properties of \(L_{\omega_1, \omega}\)-sentences and associated atomic classes. It is shown in Lemma 8.7 that the graph of the translation from a sentence to a finite diagram \((T, \Gamma)\) is arithmetic. In Theorem 5.16, we avoided a precise calculation of the translation from a complete sentence to the atomic models of a first order theory. The tools of the appendix should allow a careful computation of this complexity. Note that while, for example, we showed \(\omega\)-stability was \(\Pi^1_1\) as a property of an atomic class, we only showed it to be \(\Sigma^1_1\) as a property of the \(L_{\omega_1, \omega}\)-sentence.

## 8. Appendix: Basic definability notions for \(L_{\omega_1, \omega}\) by David Marker

Fix a vocabulary \(\tau\) and let \(\mathbb{X}_\tau\) be the Polish space of countable \(\tau\)-structures with universe \(\omega\). Our first goal is to describe the collection of codes for \(L_{\omega_1, \omega}(\tau)\)-formulas. This is analogous to the construction of Borel codes in descriptive set theory.

### Definition 8.1

- 1. A labeled tree is a non-empty tree \(T \subseteq \omega^{<\omega}\) with functions \(l\) and \(v\) with domain \(T\) such that for any \(\sigma \in T\) one of the following holds:
