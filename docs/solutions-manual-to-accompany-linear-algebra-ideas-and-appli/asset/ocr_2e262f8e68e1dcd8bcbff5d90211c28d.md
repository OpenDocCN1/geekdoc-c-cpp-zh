Notice that in equation (3.33) the coefficient of the first basis vector \(X_1\) defines the first entry of \(X'\) and the coefficient of the second basis vector \(X_2\) defines the second entry. It follows that the coordinates depend on both the basis vectors and the order in which they are listed. These comments suggest the following definition.

# **Definition 3.10** An **ordered basis** \(X_1, X_2, ..., X_n\) for a vector space \(\mathcal{V}\) is a sequence of elements of \(\mathcal{V}\) such that the set \(B = \{X_1, X_2, ..., X_n\}\) is a basis for \(\mathcal{V}\). If \(X \in \mathcal{V}\), then the **coordinate vector** for \(X\) with respect to the given basis is the vector \(X' = [x'_1, x'_2, ..., x'_n]^T \in \mathbb{R}^n\) such that

```
\(X = x'_1 X_1 + x'_2 X_2 + ... + x'_n X_n\) (3.34)
```

The vector \(X'\) is also referred to as the "\(B\) coordinate vector of \(X\)."

# **Remark.** We will at times refer to "the ordered basis \(B = \{X_1, X_2, ..., X_n\}\)." This is an abuse of notation since an ordered basis is a *sequence* of vectors and the braces "{' and '}" denote a *set*. By definition, such a reference means that \(B\) is the sequence of vectors formed by listing the elements of the stated set in the stated order.

When we refer to *the* coordinate vector for \(X\) with respect to the given basis, we are implying that \(X\) may be written as a linear combination of the \(X_j\) in only one way. This follows from the proposition below.

# **Proposition 3.8** Let \(\mathcal{V}\) be a vector space and let \(\{X_1, X_2, ..., X_n\}\) be an ordered basis for \(\mathcal{V}\). Suppose that there are scalars \(x_i\) and \(y_i\), \(1 \le i \le n\), such that

```
\(X = x_1 X_1 + x_2 X_2 + ... + x_n X_n\) \
\(X = y_1 X_1 + y_2 X_2 + ... + y_n X_n\)
```

Then \(x_i = y_i\), for all \(i\).

# **Proof.** Subtracting the preceding equalities yields

```
\(0 = (x_1 - y_1)X_1 + (x_2 - y_2)X_2 + ... + (x_n - y_n)X_n\)
```

Since the \(X_i\) are linearly independent, \(x_i - y_i = 0\) for all \(i\), proving our proposition.

If \(B = \{X_1, X_2, ..., X_n\}\) is an ordered basis of \(\mathbb{R}^n\), then formula (3.34) is equivalent to the matrix equality

```
\(X = P_B X'\)
```