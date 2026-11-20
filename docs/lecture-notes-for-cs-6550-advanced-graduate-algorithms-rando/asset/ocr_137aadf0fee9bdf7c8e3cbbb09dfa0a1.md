# Bipartite perfect matching via polynomial identity testing

Given a bipartite graph G=(V1, V2, E) where |V1|=|V2|=n,
Does G contain a perfect matching?

Tutte matrix: For graph G, Define n x n matrix A_G where:

a_ij = { x_ij if (i,j) in E
       0   otherwise }

where the x_ij are variables.

Lemma: det(A_G) != 0 iff G contains a perfect matching.

Proof: Note, det(A_G) = sum_{sigma in S_n} sgn(sigma) prod_{i=1}^n a_{i, sigma(i)}

where S_n is the set of n! permutations of {1,...,n}

and sgn(sigma) = (-1)^N(sigma) where N(sigma) = # of inversions in sigma

= (-1)^(# even cycles in sigma)

= (-1)^(n-k) where k = # cycles in sigma.

If G contains a perfect matching or then Pi a_{i, sigma(i)} = Pi x_{i, sigma(i)}

& every other perfect matching has >= 2 diff. monomials

so no cancellations.

And if det(A_G) has a non-zero term then that corresponds to a perfect matching.

Perfect matching