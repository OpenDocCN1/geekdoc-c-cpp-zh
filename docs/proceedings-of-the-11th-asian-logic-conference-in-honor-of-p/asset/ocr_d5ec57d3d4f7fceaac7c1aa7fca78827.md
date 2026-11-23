# 3.2. Comments on our former paper

Remark on Definition 3.1: The concept of a “nice r-query formula” in [1, p.331] is not exactly equivalent to that of a “disentangled r-query formula” in [4]. The former is a necessary condition for the latter. According to this difference, the class rGEN1(k,c) defined in [1] is not equal to rGEN1(k,c) defined in [4]. The former is a subclass of the latter. However, all the proofs of Proposition 4.1–4.4 in [4, pp.39–44] work under the setting of [1], too. In the current article, we adopt the concept of a “nice r-query formula” in [1].

Remark on Definition 3.3: The definition of Func(n) in [1] has a typo. That in the current article is right.

Remark on Lemma 3.1: We can replace the phrase “k,c are large enough” by more explicit one. Let c1 be the total number of symbols of the relativized propositional calculus that are neither variables nor query symbols. That is, c1 is the number of constants (0 and 1), logical symbols (⇒, etc.) and parentheses. The exact value of c1 depends on our syntactic convention on the relativized propositional calculus. Then, Lemma 3.1 holds for the phrase “k >= 3 and c >= c1” in place of “k,c are large enough”. This is shown by carefully reading [4, p.41]. However, in this article, we do not explicitly use this result.

The other remark on the former results is the following.

Proposition 3.1. Suppose that r,k,c,n are natural numbers such that r >= 2, k >= 1 and c >= 2^n. And, suppose that S is a forcing condition whose domain is {z(0),z(1),...,z(2^n - 1)}. Then, S ∈ rGEN1(k,c,n).

Proof. Suppose that F is a nice r-query formula of dimension n such that ℓ(F) >= c and that F is a tautology with respect to F. Then, S forces F, and hence S has a sub-function S' that partially forces F with respect to S. And, the cardinality of the domain of S' is less than 2^n <= c <= c^k <= ℓ(F)^k. Hence, S belongs to rGEN1(k,c,n).

# 4. The Case where r is Fixed

In this section, we investigate the case where we fix the number r of query symbols in a formula. We hope that this section assists the reader in understanding the next section. The aim of this section is to show the following lemma.

Lemma 4.1. Let r >= 2 be a natural number. Then, there exists a primitive recursive oracle D such that D is r-Dowd.