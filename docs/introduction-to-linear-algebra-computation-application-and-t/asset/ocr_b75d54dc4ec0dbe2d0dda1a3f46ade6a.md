= (-2)(1)(-1)(4)(-22) = -176.

The next few results allow us to add one more statement to Theorem 2.17.

# Lemma 2.6 Let A and B be two square matrices of the same dimensions.

+   i. If A is equivalent to B, then |A| = a|B| for some scalar a ≠ 0.

+   ii. If A has a row (or column) of 0's, then |A| = 0.

+   iii. |I| = 1.

+   iv. If A has two identical rows or columns, then |A| = 0.

# Proof 2.23 To prove i, the best proof is a proof by induction on m, where

```
A \xrightarrow{op_1} A_1 \xrightarrow{op_2} ... \xrightarrow{op_{m-1}} A_m \xrightarrow{op_m} B.
```

To prove the result for m = 1 we simply appeal to Theorem 2.20.ii-iv. Now assume the statement is true for m = k and prove for m = k + 1. So we have

```
A \xrightarrow{op_1} A_1 \xrightarrow{op_2} ... \xrightarrow{op_k} A_k \xrightarrow{op_{k+1}} B.
```

By induction, |A| = b|A_k| for b ≠ 0. By Theorem 2.20.ii-iv again, |A_k| = c|B| for c ≠ 0. Hence, |A| = (bc)|B| where bc ≠ 0 as desired.

To prove ii one merely expands the determinant on the row (or column) of 0's in A to get the desired result.

To prove iii simply appeal to Theorem 2.20.v.

The proof of iv is left as an exercise.

# Theorem 2.21 For an n x n square matrix A the following are equivalent:

+   i. A is invertible.

+   ii. A is equivalent to I.

+   iii. The linear system AX = B has a unique solution for any B ∈ R^n.

+   iv. A is a product of elementary matrices.

+   v. The linear system AX = 0 has only the trivial solution.

+   vi. rk(A) = n.

+   vii. |A| ≠ 0.

# Proof 2.24 We show that ii is equivalent to vii. If A is equivalent to I, then by Lemma 2.6.i and iii, |A| = a|I| = a ≠ 0. By contrapositive, if A is not equivalent to I, then the reduced row-echelon form R of A must have a row of 0's. By Lemma 2.6.i and iv, |A| = a|R| = a · 0 = 0.