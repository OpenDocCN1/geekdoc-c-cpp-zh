We now argue that if the algorithm wrongly outputs “prime”, then \( x \in S_{2^m} \). In order for the algorithm to wrongly output “prime”, it must be the case that the randomly chosen \( x \) of the algorithm satisfies either:

\( x^m = x^{2^m} = ... = x^{2^k m} = 1 \, \text{mod} \, n \, \text{or} \, \exists i \, \text{s.t.} \, x^{2^i m} = -1 \, \text{mod} \, n \).

In the first case, trivially, \( x \in S_{2^m} \). In the second case, from our definition of \( b \), it follows that \( b \ge i \), and hence \( x^{2^i m} = \pm 1 \) so \( x \in S_{2^m} \). Thus in either of these cases, \( x \in S_{2^m} \). By Lemma 14, \( S_{2^m} \) is a proper subgroup of \( \mathbb{Z}_n^* \). Hence the probability of choosing an \( x \) that fails to find a nontrivial root of 1 is at least 1/2, as claimed.

# ## References

+   [1] L.M. Adleman and A.M.D. Huang. recognizing primes in random polynomial time. In *ACM Symposium on Theory of Computing (STOC)*, 2002.

+   [2] M. Agrawal and S. Biswas. Primality and identity testing via chinese remaining. *Journal of the ACM*, 50:429–443, 1999.

+   [3] M. Agrawal, N. Kayal, and N. Saxena. Primes is in p. *Annals of Mathematics*, 160:781–793, 2004.

+   [4] W.R. Alford, A. Granville, and C. Pomerance. There are infinitely many carmichael numbers. *Annals of Mathematics*, 139:703–722, 1994.

+   [5] G.L. Miller. Riemanns hypothesis and tests for primality. *Journal of Computer and Systems Sciences*, 13:300–317, 1976.

+   [6] M.O. Rabin. Probabilistic algorithms. *Algorithms and Complexity, Recent Results and New Directions*, 1976.

+   [7] B. Rosser. Explicit bounds on some functions of prime numbers. *American Journal of Mathematics*, 63(1):211–232, 1941.

+   [8] R. Solovay and V. Strassen. A fast monte carlo test for primality. *SIAM Journal on Computing*, 6:84–85, 1977.