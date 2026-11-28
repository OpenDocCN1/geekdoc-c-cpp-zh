# [M-5] conj() — Complex conjugate

# Syntax

```
numeric matrix  conj(numeric matrix Z)
void            _conj(numeric matrix A)
```

# Description

conj(Z) returns the elementwise complex conjugate of Z, that is, conj(a+bi) = a - bi. conj() may be used with real or complex matrices. If Z is real, Z is returned unmodified.

_conj(A) replaces A with conj(A). Coding _conj(A) is equivalent to coding A = conj(A), except that less memory is used.

# Remarks

Given m x n matrix Z, conj(Z) returns an m x n matrix; it does not return the transpose. To obtain the conjugate transpose matrix, also known as the adjoint matrix, adjugate matrix, Hermitian adjoint, or Hermitian transpose, code

Z'

See [M-2] op_transpose.

A matrix equal to its conjugate transpose is called Hermitian or self-adjoint, although in this manual, we often use the term symmetric.

# Conformability

conj(Z):
    Z:      r x c
    result: r x c

_conj(A):
    input:
    A:      r x c
    output:
    A:      r x c