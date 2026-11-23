
descriptive set theory, suggested by Dave Marker, the same applies for the atomic class case.

To demonstrate absoluteness of various concepts of infinitary logic we need the full strength of the Shoenfield absoluteness lemma. In this section, we work with atomic classes, Definition 3.2. We noted Shelah's observation Theorem 3.7 that each $\aleph_1$-categorical sentence of $L_{\omega_1, \omega}$ determines such a class. In this section we first show absoluteness for various properties of atomic classes. In the last theorem, we show that the properties for sentences of $L_{\omega_1, \omega}$ remain absolute although in some cases they are more complex. The Appendix (written by David Marker) makes a precise definition of a formula in $L_{\omega_1, \omega}$ as a subset of $\omega^{<\omega}$ so that we can apply descriptive set theoretic techniques. It gives an effective analysis of the transformation in Theorem 3.3. The appendix fixes some notation for the rest of the paper and clarifies the complexity of a number of basic notions; e.g., that the collection of complete sentences in $L_{\omega_1, \omega}$ is complete $\Pi^1_1$.

### Theorem 5.1 (Shoenfield absoluteness Lemma)
If

- 1. $V \subset V'$ are models of ZF with the same ordinals and
- 2. $\phi$ is a lightface $\Pi^1_2$ predicate of a set of natural numbers

then for any $A \subset N, V \models \phi(A)$ iff $V' \models \phi(A)$.

Note that this trivially gives the same absoluteness results for $\Sigma^1_2$-predicates.

### Lemma 5.2 (Atomic models)

- 1. 'T has an atomic model' is an arithmetic property of T.
- 2. 'M is an atomic model of T' is an arithmetic property of M and T.
- 3. For any vocabulary $\tau$, the class of countable atomic $\tau$-structures, M, is Borel.

Proof. The first condition is given by: for every formula $\phi(\mathbf{x})$ there is a $\psi(\mathbf{x})$, consistent with T, such that $\psi(\mathbf{x}) \to \phi(\mathbf{x})$ and for every $\chi(\mathbf{x})$, $\psi(\mathbf{x}) \to \chi(\mathbf{x})$ or $\psi(\mathbf{x}) \to \neg\chi(\mathbf{x})$. Let $\theta(M, T)$ be the arithmetic predicate of the reals M, T asserting that T is the theory of M. Now the third condition is a $\Delta^1_1$-predicate of M given by: there exists (for all) T such that $\theta(M, T)$ and for every $\mathbf{a} \in M$, there exists a T-atom $\psi(\mathbf{x})$ such that $M \models \psi(\mathbf{a})$. [52]

Earlier versions of this paper had weaker characterizations; e.g., a $\Sigma^1_3$ characterization of $\omega$-stability and $\Pi^1_2$ characterization of excellence. Marker pointed out the application of Harrison's theorem, Fact 5.4.ii, to improve the result to $\Pi^1_1$.

### Definition 5.3
$x \in \omega^\omega$ is hyperarithmetic if $x \in \Delta^1_1$. $x$ is hyperarithmetic in $y$, written $x \le_{hyp} y$, if $x \in \Delta^1_1(y)$.

### Fact 5.4
- 1. The predicate \(\{(x, y) : x \le_{hyp} y\}\) is \(\Pi^1_1\).
- 2. If \(K \subset \omega^\omega\) is \(\Sigma^1_1\), then for any \(y\), \(K\) contains an element which is not hyperarithmetic in \(y\) if and only if \(K\) contains a perfect set.

The unrelativized version of statement 1) is II.1.4.ii of [Sae90]; the relativized version is 7.15 of [Mar]. Again, the unrelativized version of statement 2) is III.6.2 of [Sae90]; in this case the relativization is routine.

In the next theorem, the atomic set \(A\) must be regarded as an element of \(\omega^\omega\). There are at least two ways to think of this: 1) a pair \((M, A)\) where \(M\) is a countable atomic model of \(T\) and \(A\) is a subset (automatically atomic) of \(M\) or 2) as a pair \((A, \Phi)\) where \(\Phi\) is the diagram of \(A\) as an atomic subset of the monster model \(\mathbb{M}\).

### Lemma 5.5 (Marker)
Let \(K\) be an atomic class (Definition 3.2) with a countable complete first order theory \(T\).

- 1. Let \(A\) be a countable atomic set. The predicate of \(p\) and \(A\), ‘\(p\) is in \(S_{at}(A)\)’, is arithmetic.
- 2. ‘\(S_{at}(A)\) is countable’ is a \(\Pi^1_1\)-predicate of \(A\).

Proof. i) Note first that ‘q(x) is a principal type over \(\emptyset\) in T’ is an arithmetic property. Now p is in S_at(A) if and only if for all a in A, p |- a is a principal type. So this is also arithmetic. ii) By i), the set of p such that ‘p is in S_at(A)’ is arithmetic (a fortiori $\Sigma^1_1$) in A. Since the continuum hypothesis holds for $\Sigma^1_1$-sets, ‘S_at(A) is countable’ is formalized by: \((\forall p)[p \in S_{at}(A) \to (p \le_{hyp} A)], \)

which is \(\Pi^1_1\).

In order to show the absoluteness of excellence we need some more detail on the notion of independence. We will use item i) of Definition 4.1. The independent families of models [She83b, Bal09] in that definition are indexed by subsets of n with strictly less than n elements; we denote this partial order by P^-(n). We will show that independence of models is an arithmetic property.

### Definition 5.6
- 1. A complete type p over A splits over B subset A if there are b, c in A which realize the same type over B and a formula phi(x, y) with phi(x, b) in p and not phi(x, c) in p.
- 2. Let ABC be atomic. We write $A \perp B$ and say $A$ is free or independent over $B$ over $C$ if for any finite sequence $a$ from $A$, tp$(a/B)$ does not split over some finite subset of $C$.

### Lemma 5.7
Let $T$ be a complete countable first order theory. The properties that the class of atomic models of $T$ is

- 1. $\omega$-stable
- 2. excellent

are each given by a $\Pi^1_1$-formula of set theory and so are absolute.

Proof. 1) The class of atomic models of $T$ is $\omega$-stable if and only if for every atomic model $M$, '$Sat(M)$ is countable'. This property is $\Pi^1_1$ by Lemma 5.5.

2) The class of atomic models of $T$ is excellent if and only if for any finite set of countable atomic models $\{A_s : s \in \mathcal{P}^-(n)\}$ that form an independent system, with $A = \bigcup \{A_s : s \in \mathcal{P}^-(n)\}$ , $Sat(A)$ is countable. Here we have universal quantifiers over finite sequences of models (using a pairing function, this is quantifying over a single real). The stipulation that the diagram is independent requires repeated use of the statement $A \perp_C B$, where $A, B, C$ are finite unions of the models in the independent system. This requires quantification over finite sequences from the $A_s$; thus, it is arithmetic. The assertion '$Sat(A)$ is countable' is again $\Pi^1_1$ by Lemma 5.5 and we finish.

### Lemma 5.8
The property that an atomic class $K$ has arbitrarily large models is absolute. In fact it is $\Sigma^1_1$.

Proof. Let $K$ be the class of atomic models of a first order theory $T$ in a vocabulary $\tau$. $K$ has arbitrarily large models if and only there are $\bar{T}, \bar{\tau}, M$ and $C$ such that $\bar{T}$ is a Skolemization of $T$ in a vocabulary $\bar{\tau}$ and $M$ is a countable model of $\bar{T}$ such that $M \models \tau$ is atomic and $M$ contains an infinite set $C$ of $\bar{\tau}$-indiscernibles. This formula is $\Sigma^1_1$.

Finally, following Lessmann [Les05, Bal09], we prove that the absolute 'Baldwin-Lachlan'-characterization of first order $\aleph_1$-category has a natural translation to the $L_{\omega_1, \omega}$ situation; the resulting property of atomic classes is absolute and in ZFC it implies $\aleph_1$-categoricity. But we do not see how to derive it from $\aleph_1$-categoricity without using the Continuum hypothesis. We need some definitions. To be a bit more specific we speak of Vaughtian triples instead of Vaughtian pairs.

### Definition 5.9
The formula \(\phi(x, c)\) with \(c \in M \in K\), is big if for any \(M' \supseteq A\) with \(M' \in K\) there exists an \(N'\) with \(M' \prec_K N'\) and with a realization of \(\phi(x, c)\) in \(N' - M'\).

This definition has no requirements on the cardinality of \(M, M', N'\) so it is saying that \(\phi(x, c)\) has as many solutions as the size of the largest models in \(K\). This condition is equivalent to one on countable models. A translation of Lemma 25.2 of [Bal09] gives:

### Lemma 5.10
Let \(A \subseteq M\) and \(\phi(x, c)\) be over \(A\). The following are equivalent.

- 1. There is an \(N\) with \(M \prec N\) and \(c \in N - M\) satisfying \(\phi(x, c)\);
- 2. \(\phi(x, c)\) is big.

The significance of this remark is that it makes ‘\(\phi(x, c)\) is big’ a \(\Sigma^1_1\) predicate.

### Definition 5.11
- 1. A triple \((M, N, \phi)\) where \(M \prec N \in K\) with \(M \neq N\), \(\phi\) defined on \(M\), \(\phi\) big, and \(\phi(M) = \phi(N)\) is called a Vaughtian triple.
- 2. We say \(K\) admits \((\kappa, \lambda)\), witnessed by \(\phi\), if there is a model \(N \in K\) with \(|N| = \kappa\) and \(|\phi(N)| = \lambda\) and \(\phi\) is big.

Now we have the partial characterization.

### Lemma 5.12
Let \(K\) be a class of atomic models. If \(K\) is \(\omega\)-stable and has no Vaughtian triples then \(K\) is \(\aleph_1\)-categorical. The hypothesis of this statement is \(\Pi^1_1\).

Proof. The sufficiency of the condition is found by tracing results in [Bal09]: \(\omega\)-stability gives the existence of a quasiminimal formula \(\phi\). Note from the proof of Theorem 24.1 in [Bal09] that \(\omega\)-stability is sufficient to show that there are prime models over independent subsets of cardinality \(\aleph_1\). (The point of excellence is that higher dimensional amalgamation is needed to extend this result to larger sets.) So if \(|M| = \aleph_1\), there is an \(N \prec_K M\) which is prime over a basis for \(\phi(M)\). As noted in Chapter 2 of [Bal09], this determines \(N\) up to isomorphism (again without use of excellence because we are in \(\aleph_1\)). So we are done unless \(N \cong M\). But then Löwenheim-Skolem gives us a countable Vaughtian triple, contrary to hypothesis.

Since the second condition below is true if \(2^{\aleph_0} < 2^{\aleph_1}\) and we have shown the conclusion of that condition is absolute, we have:

### Corollary 5.13
\(\aleph_1\)-categoricity is absolute for atomic classes if and only if in ZFC \(\aleph_1\)-categoricity implies countable amalgamation and \(\omega\)-stability.
