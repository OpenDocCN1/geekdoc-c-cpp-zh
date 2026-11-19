We now list some basic properties of matrix multiplication:

# Theorem 1.6 For matrices A, B, C and I (the identity matrix) of the appropriate dimensions the following statements are true:

+   i. A(BC) = (AB)C.

+   ii. A(B + C) = AB + AC and (B + C)A = BA + CA.

+   iii. a(AB) = (aA)B = A(aB).

+   iv. AI = A and IA = A.

+   v. (AB)^T = B^T A^T.

Proof 1.7 We prove some of the statements and leave the rest as exercises. First, we establish the notation A = [a_ij], B = [b_ij] and C = [c_ij]. To prove ii, we first set our dimensions: A \in M_{mn} and B, C \in M_{nr}. Then

A(B + C) = [a_ij]([b_ij] + [c_ij]) = [a_ij][b_ij + c_ij]

= [ \sum_{k=1}^n a_{ik}(b_{kj} + c_{kj}) ] = [ \sum_{k=1}^n (a_{ik}b_{kj} + a_{ik}c_{kj}) ] = [ \sum_{k=1}^n a_{ik}b_{kj} + \sum_{k=1}^n a_{ik}c_{kj} ]

= [ \sum_{k=1}^n a_{ik}b_{kj} ] + [ \sum_{k=1}^n a_{ik}c_{kj} ] = AB + AC.

Using the same notation and dimensions, we prove v. To ensure lucidity, we also establish the notation: B^T = [d_ij] and A^T = [e_ij] where d_ij = b_ji and e_ij = a_ji for all i and j. Then

(AB)^T = [ \sum_{k=1}^n a_{ik}b_{kj} ]^T = [ \sum_{k=1}^n a_{jk}b_{ki} ] = [ \sum_{k=1}^n c_{kj}d_{ik} ]

= [ \sum_{k=1}^n d_{ik}c_{kj} ] [d_ij][e_ij] = B^T A^T.

We warn the reader that there are certain very basic properties which matrix multiplication does not enjoy. For one, we do not have the commutative property, i.e. that AB = BA is not true in general, even for square matrices.

Example 1.11 Set A = [1 0; 0 0] and B = [0 1; 0 0]. Then one can easily check that AB \neq BA.