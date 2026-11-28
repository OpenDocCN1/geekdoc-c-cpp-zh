
## [M-5] vec() — Stack matrix columns

### Syntax

```
transmorphic colvector vec(transmorphic matrix T)
transmorphic colvector vech(transmorphic matrix T)
transmorphic matrix invvech(transmorphic colvector v)
```

### Description

vec(T) returns T transformed into a column vector with one column stacked onto the next.

vech(T) returns square and typically symmetric matrix T transformed into a column vector; only the lower half of the matrix is recorded.

invvech(v) returns vech()-style column vector v transformed into a symmetric (Hermitian) matrix.

### Remarks

Remarks are presented under the following headings:

Example of vec()
Example of vech() and invvech()

### Example of vec()

```
: x

       1   2   3
    +-------------+
  1 |  1   2   3  |
  2 |  4   5   6  |
    +-------------+

: vec(x)
       1
    +-----+
  1 |  1  |
  2 |  4  |
  3 |  2  |
  4 |  5  |
  5 |  3  |
  6 |  6  |
    +-----+
```

### Example of vech() and invvech()

```
: x
[symmetric]
     1   2   3
  1  1
  2  2   4
  3  3   6   9
```

```
: v = vech(x)
: v
     1
  1  1
  2  2
  3  3
  4  4
  5  6
  6  9
```

```
: invvech(v)
[symmetric]
     1   2   3
  1  1
  2  2   4
  3  3   6   9
```

### Conformability

vec(T):
  T:      r x c
  result: r * c x 1

vech(T):
  T:      n x n
  result: ((n+1)/2) x 1

invvech(v):
  v:      ((n+1)/2) x 1
  result: n x n

### Diagnostics

vec(T) cannot fail.

vech(T) aborts with error if T is not square. vech() records only the lower triangle of T; it does not require T be symmetric.

invvech(v) aborts with error if v does not have 0, 1, 3, 6, 10, ... rows.

### Also see

- [M-4] manipulation — Matrix manipulation

## [M-6] Mata glossary of common terms

### Description

Commonly used terms are defined here.

### Mata glossary

### arguments

The values a function receives are called the function's arguments. For instance, in lud(A, L, U), A, L, and U are the arguments.

### array

An array is any indexed object that holds other objects as elements. Vectors are examples of 1-dimensional arrays. Vector v is an array, and v[1] is its first element. Matrices are 2-dimensional arrays. Matrix X is an array; and X[1, 1] is its first element. In theory, one can have 3-dimensional, 4-dimensional, and higher arrays; although Mata does not directly provide them. See [M-2] subscripts for more information on arrays in Mata.

Arrays are usually indexed by sequential integers, but in associative arrays, the indices are strings that have no natural ordering. Associative arrays can be 1-dimensional, 2-dimensional, or higher. If A were an associative array, then A["first"] might be one of its elements. See [M-5] array() for associative arrays in Mata.

### binary operator

A binary operator is an operator applied to two arguments. In 2-3, the minus sign is a binary operator, as opposed to the minus sign in -9, which is a unary operator.

### broad type

Two matrices are said to be of the same broad type if the elements in each are numeric, are string, or are pointers. Mata provides two numeric types, real and complex. The term broad type is used to mask the distinction within numeric and is often used when discussing operators or functions. One might say, “The comma operator can be used to join the rows of two matrices of the same broad type,” and the implication of that is that one could join a real to a complex. The result would be complex. Also see, eltype, and orgtype.

### c-conformability

Matrix, vector, or scalar A is said to be c-conformable with matrix, vector, or scalar B if they have the same number of rows and columns (they are p-conformable), or if they have the same number of rows and one is a vector, or if they have the same number of columns and one is a vector, or if one or the other is a scalar. c stands for colon; c-conformable matrices are suitable for being used with Mata's :op operators. A and B are c-conformable if and only if

| A | B |
|---|---|
| r × c | r × c |
| r × 1 | r × c |
| 1 × c | r × c |
| 1 × 1 | r × c |
| r × c | r × 1 |
| r × c | 1 × c |
| r × c | 1 × 1 |

The idea behind c-conformability is generalized elementwise operation. Consider C=A:#B. If A and B have the same number of rows and have the same number of columns, then C[i,j] = [A[i,j]#B[i,j]]. Now say that A is a column vector and B is a matrix. Then ||Cij|| = ||Aij#Bij||; each element of A is applied to the entire row of B. If A is a row vector, each column of A is applied to the entire column of B. If A is a scalar, A is applied to every element of B. And then all the rules repeat, with the roles of A and B interchanged. See [M-2] op_colon for a complete definition.

### class programming

See object-oriented programming.

### colon operators

Colon operators are operators preceded by a colon, and the colon indicates that the operator is to be performed elementwise. A:#B indicates element-by-element multiplication, whereas A#B indicates matrix multiplication. Colons may be placed in front of any operator. Usually one thinks of elementwise as meaning cij = aij <op> bij, but in Mata, elementwise is also generalized to include c-conformability. See [M-2] op_colon.

### column-major order

Matrices are stored as vectors. Column-major order specifies that the vector form of a matrix is created by stacking the columns. For instance,

```
: A 1 2
    1 1 4
    2 2 5
    3 3 6
```

is stored as

| | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 1 | 1 | 2 | 3 | 4 | 5 | 6 |

in column-major order. The LAPACK functions use column-major order. Mata uses row-major order. See row-major order.

### colvector

See vector, colvector, and rowvector.

### complex

A matrix is said to be complex if its elements are complex numbers. Complex is one of two numeric types in Stata, the other being real. Complex is generally used to describe how a matrix is stored and not the kind of numbers that happen to be in it: complex matrix Z might happen to contain real numbers. Also see type, eltype, and orgtype.

### condition number

The condition number associated with a numerical problem is a measure of that quantity's amenability to digital computation. A problem with a low condition number is said to be well conditioned, whereas a problem with a high condition number is said to be ill conditioned.

Sometimes reciprocals of condition numbers are reported and yet authors will still refer to them sloppily as condition numbers. Reciprocal condition numbers are often scaled between 0 and 1, with values near epsilon(1) indicating problems.

### conformability

Conformability refers to row-and-column matching between two or more matrices. For instance, to multiply A*B, A must have the same number of columns as B has rows. If that is not true, then the matrices are said to be nonconformable (for multiplication).

Three kinds of conformability are often mentioned in the Mata documentation: p-conformability, c-conformability, and r-conformability.

### conjugate

If z = a + bi, the conjugate of z is conj(z) = a - bi. The conjugate is obtained by reversing the sign of the imaginary part. The conjugate of a real number is the number itself.

### conjugate transpose

See transpose.

### data matrix

A dataset containing n observations on k variables in often stored in an n × k matrix. An observation refers to a row of that matrix; a variable refers to a column. When the rows are observations and the columns are variables, the matrix is called a data matrix.

### declarations

Declarations state the eltype and orgtype of functions, arguments, and variables. In

```
real matrix myfunc(real vector A, complex scalar B)
{
    real scalar i
    ...
}
```

the real matrix is a function declaration, the real vector and complex scalar are argument declarations, and real scalar i is a variable declaration. The real matrix states the function returns a real matrix. The real vector and complex scalar state the kind of arguments myfunc() expects and requires. The real scalar i helps Mata to produce more efficient compiled code.

Declarations are optional, so the above could just as well have read

```
function myfunc(A, B)
{
    ...
}
```

When you omit the function declaration, you must substitute the word function.

When you omit the other declarations, transmorphic matrix is assumed, which is fancy jargon for a matrix that can hold anything. The advantages of explicit declarations are that they reduce the chances you make a mistake either in coding or in using the function, and they assist Mata in producing more efficient code. Working interactively, most people omit the declarations.

See [M-2] declarations for more information.

### defective matrix

An n × n matrix is defective if it does not have n linearly independent eigenvectors.

### dereference

Dereferencing is an action performed on pointers. Pointers contain memory addresses, such as 0x2a41228. One assumes something of interest is stored at 0x2a41228, say, a real scalar equal to 2. When one accesses that 2 via the pointer by coding *ptr, one is said to be dereferencing the pointer. Unary * is the dereferencing operator.

### diagonal matrix

A matrix is diagonal if its off-diagonal elements are zero; A is diagonal if A[i,j] = 0 for i != j. Usually, diagonal matrices are also square. Some definitions require that a diagonal matrix also be a square matrix.
