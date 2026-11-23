**Definition 5.3** $x \in \omega^\omega$ is hyperarithmetic if $x \in \Delta^1_1$. $x$ is hyperarithmetic in $y$, written $x \le_{hyp} y$, if $x \in \Delta^1_1(y)$. 

**Fact 5.4** 1. The predicate \(\{(x, y) : x \le_{hyp} y\}\) is \(\Pi^1_1\). 2. If \(K \subset \omega^\omega\) is \(\Sigma^1_1\), then for any \(y\), \(K\) contains an element which is not hyperarithmetic in \(y\) if and only if \(K\) contains a perfect set. 

The unrelativized version of statement 1) is II.1.4.ii of [Sae90]; the relativized version is 7.15 of [Mar]. Again, the unrelativized version of statement 2) is III.6.2 of [Sae90]; in this case the relativization is routine. 

In the next theorem, the atomic set \(A\) must be regarded as an element of \(\omega^\omega\). There are at least two ways to think of this: 1) a pair \((M, A)\) where \(M\) is a countable atomic model of \(T\) and \(A\) is a subset (automatically atomic) of \(M\) or 2) as a pair \((A, \Phi)\) where \(\Phi\) is the diagram of \(A\) as an atomic subset of the monster model \(\mathbb{M}\). 

**Lemma 5.5** (Marker) Let \(K\) be an atomic class (Definition 3.2) with a countable complete first order theory \(T\). 

+   1. Let \(A\) be a countable atomic set. The predicate of \(p\) and \(A\), ‘\(p\) is in \(S_{at}(A)\)’, is arithmetic. 

+   2. ‘\(S_{at}(A)\) is countable’ is a \(\Pi^1_1\)-predicate of \(A\). 

Proof. i) Note first that ‘q(x) is a principal type over \(\emptyset\) in T’ is an arithmetic property. Now p is in S_at(A) if and only if for all a in A, p |- a is a principal type. So this is also arithmetic. ii) By i), the set of p such that ‘p is in S_at(A)’ is arithmetic (a fortiori Sigma^1_1) in A. Since the continuum hypothesis holds for Sigma^1_1-sets, ‘S_at(A) is countable’ is formalized by: \((\forall p)[p \in S_{at}(A) \to (p \le_{hyp} A)], \)

which is \(\Pi^1_1\). 

In order to show the absoluteness of excellence we need some more detail on the notion of independence. We will use item i) of Definition 4.1. The independent families of models [She83b, Bal09] in that definition are indexed by subsets of n with strictly less than n elements; we denote this partial order by P^-(n). We will show that independence of models is an arithmetic property. 

**Definition 5.6** 1. A complete type p over A splits over B subset A if there are b, c in A which realize the same type over B and a formula phi(x, y) with phi(x, b) in p and not phi(x, c) in p.