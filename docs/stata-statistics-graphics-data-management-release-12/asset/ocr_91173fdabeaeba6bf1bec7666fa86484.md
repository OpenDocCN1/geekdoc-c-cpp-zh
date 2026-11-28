r-conformability is often required of the arguments for functions that would otherwise naturally be expected to require scalars. See R-conformability in [M-5] normal() for an example.

# real

A matrix is said to be a real matrix if its elements are all reals and it is stored in a real matrix. Real is one of the two numeric types in Mata, the other being complex. Also see type, eltype, and orgtype.

# row-major order

Matrices are stored as vectors. Row-major order specifies that the vector form of a matrix is created by stacking the rows. For instance,

```
: A
      1  2  3
    1  1  2  3
    2  4  5  6
```

is stored as

```
      1  2  3  4  5  6
    1  1  2  3  4  5  6
```

in row-major order. Mata uses row-major order. The LAPACK functions use column-major order. See column-major order.

# rowvector

See vector, colvector, and rowvector.

# scalar

A special case of a matrix with one row and one column. A scalar may be substituted anywhere a matrix, vector, column vector, or row vector is required, but not vice versa.

# Schur decomposition

The Schur decomposition of a matrix, A, can be written as

```
Q'AQ = T
```

where T is in Schur form and Q, the matrix of Schur vectors, is orthogonal if A is real or unitary if A is complex. See [M-5] schurd().

# Schur form

There are two Schur forms: real Schur form and complex Schur form.