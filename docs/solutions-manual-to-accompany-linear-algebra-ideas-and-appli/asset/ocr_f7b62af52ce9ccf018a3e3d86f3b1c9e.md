Proof. Statement 2 above Theorem 2.2 shows that the nonpivot matrices are linear combinations of the set pivot matrices. Hence, we need only prove the linear independence of the set pivot matrices. Consider the dependency equation

```
x_1 A_{i_1} + x_2 A_{i_2} + \dots + x_p A_{i_p} = \mathbf{0}
```

where the \(A_{i_j}\) are the pivot matrices. Then

```
x_1 A_1 + x_2 A_2 + \dots + x_k A_k = \mathbf{0}
```

where \(x_j = 0\) if \(A_j\) is not a pivot matrix. But then

```
X = [x_1, x_2, \dots, x_k]'
```

is a solution to the dependency system for which all the nonpivot variables equal 0. The zero vector is also a solution to the dependency equation for which all the nonpivot variables equal 0. Since the solution is uniquely determined by the values of the nonpivot variables, it follows that \(X = \mathbf{0}\), proving linear independence.

Recall that the span of a set of elements in a vector space is the set of all their linear combinations. The following proposition says, roughly, that linearly dependent vectors do not contribute to the span.

# **Proposition 2.1** Let \(\{A_1, A_2, \dots, A_k\}\) be a set of elements of some vector space \(\mathcal{V}\) such that \(A_{i_k}\) is a linear combination of \(\{A_1, A_2, \dots, A_{k-1}\}\). Then

```
\text{span}\{A_1, A_2, \dots, A_{k-1}\} = \text{span}\{A_1, A_2, \dots, A_k\} \quad (2.4)
```

Proof. Let

```
\mathcal{U} = \text{span}\{A_1, A_2, \dots, A_{k-1}\}
\mathcal{W} = \text{span}\{A_1, A_2, \dots, A_k\}
```

We must show that every element of \(\mathcal{U}\) also belongs to \(\mathcal{W}\) and, conversely, every element of \(\mathcal{W}\) also belongs to \(\mathcal{U}\). If \(X \in \mathcal{U}'\), then there are scalars \(c_1, c_2, \dots, c_{k-1}\) such that

```
X = c_1 A_1 + c_2 A_2 + \dots + c_{k-1} A_{k-1}
= c_1 A_1 + c_2 A_2 + \dots + c_{k-1} A_{k-1} + 0 A_k
```

which is an element of \(\mathcal{W}\). Hence every element of \(\mathcal{U}\) also belongs to \(\mathcal{W}\).