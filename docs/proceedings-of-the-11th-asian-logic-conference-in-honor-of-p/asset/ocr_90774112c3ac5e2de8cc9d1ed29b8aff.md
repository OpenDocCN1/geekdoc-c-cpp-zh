It turns out that there are a number of applications of limitwise monotonicity in the literature, and we will explore some of these in this paper. They include quite a number of problems in linear orderings, trees, p-groups, computable spectra of \(\aleph_1\)-categorical structures, and general computable model theory in and around prime models. Many of these applications require that the notion be applied in relativized form, and we will explore this, proving some general theorems about such sets.

Because of the connection between limitwise monotonic sets and applications, we will try to understand when it is possible to find a nonlimitwise monotonic set below a given degree. We therefore introduce the following concept.

**Definition 1.5.** A degree \(\mathbf{a}\) is *totally limitwise monotonic* if every set \(B \le_T \mathbf{a}\) is a limitwise monotonic set.

We prove the following result.

**Theorem 1.6.** A computably enumerable degree \(\mathbf{a}\) is *totally limitwise monotonic* if and only if \(\mathbf{a}\) is non-high.

Thus, for example, if a non-high computably enumerable degree \(\mathbf{a}\) can compute a set, then there is a computable equivalence structure having classes of exactly those sizes.

Additionally, we will look at the situation where limitwise monotonicity seems not to be enough, but certain variations suffice, such as \(\eta\)-representations. Here we will show that for the question of strong \(\eta\)-representations, the variation of limitwise monotonicity introduced by Kach and Turetsky (see [20]) does not suffice.

**Theorem 1.7** (Turetsky). There is a set \(S\) with a computable strong \(\eta\)-representation that is not support strictly increasing \(\mathbf{0}'\)-limitwise monotonic on \(\mathbb{Q}\).

In the last section, we introduce a new notion which we term the *limitwise monotonic spectrum* of a set. The idea here is that we wish to recast the relationship between limitwise monotonicity and degrees of unsolvability in a more abstract setting. This leads to the following definition.

**Definition 1.8.** If \(S \subseteq \omega\) is any nonempty set, define the *limitwise monotonic spectrum* of \(S\) (denoted LMSpec(\(S\))) to be the set

\(\text{LMSpec}(S) := \{ \mathbf{a} : S \text{ is a-limitwise monotonic} \}.\)