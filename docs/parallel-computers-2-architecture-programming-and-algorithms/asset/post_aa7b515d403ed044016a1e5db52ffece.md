
required in some form, in any language that requires array operands to conform.

### Rank-reducing functions

It has been shown that the rank of an array object may be reduced by indexing or selection. Another way in which it may be reduced is by the repeated use of a binary operator between elements in one or more dimensions of the array. Although this could be described in the language as a sequence of operations, this would not give the opportunity of using parallelism for the reduction. For example the sum of N elements can be performed in log2 N steps in parallel (see § 5.2.2). Table 4.1 gives a list of the most common reduction operations. Each have two parameters, the array and the dimension along which the reduction is to be performed. Functions should also provide for a reduction over all of the dimensions of the array. In APL similar functions are provided as composite operators where @/ gives the reduction using the binary operator @. The syntax of combining operators is considered in a paper by Iverson (1979).

TABLE 4.1 Reduction functions for array extensions to FORTRAN. A is integer or real, B is logical. Provision should also be made to extend the action of these functions to all dimensions, perhaps by omitting the second parameter.

| Function | Operation | Reduction |
| :--- | :--- | :--- |
| SUM(A,k) | + | \(\sum_{i_k} A(i_1, \dots, i_k, \dots, i_l)\) |
| PROD(A,k) | • | \(\prod_{i_k} A(i_1, \dots, i_k, \dots, i_l)\) |
| AND(B,k) | ^ | and \(B(i_1, \dots, i_k, \dots, i_l)\) |
| OR(B,k) | v | or \(B(i_1, \dots, i_k, \dots, i_l)\) |
| MAX(A,k) | >= | max \(_{i_k} \{ A(i_1, \dots, i_k, \dots, i_l) \}\) |
| MIN(A,k) | <= | min \(_{i_k} \{ A(i_1, \dots, i_k, \dots, i_l) \}\) |

### Rank-increasing functions

It is often necessary to increase the rank of an object to obtain conformity. The most frequent use of this is in operations between scalars and arrays. This is often termed broadcasting in parallel scalars and arrays. computation, because a copy of the scalar is broadcast as the second operand to every element of the array. This action may be regarded more generally as the coercion of a scalar, by repetition, into a conforming array. This particular example is unambiguous and can be implied simply by relaxing the rule which requires conformity between operands, allowing scalars and arrays to be mixed freely within expressions.

This is not true however for the more general case. Operations between vectors and matrices for example can be performed either by repeating the vector as a row, or as a column, to obtain conformity with the matrix. In general there are "C_r ways in which an r-dimensional 'square' array may be coerced into an n-dimensional 'square' array, where

"C_r = n! / r!(n-r)!

If arrays have different ranges in each dimension, the number of possibilities may be restricted, or even vanish. However, it is a good idea to introduce this coercion as an explicit operation or function call, so that error checking may be provided. Again the example of matrix multiplication illustrates this. Only one function need be required to perform any coercion by repetition. Thus, for example,

```
XPND(A,k,N)
```

is an array formed by the repetition of A, N times along its kth dimension. For example if V is a vector of N elements then

```
XPND(V,1,N)
```

is an N x N matrix formed by the repetition of V as rows of the matrix and

```
XPND(V,2,N)
```

is formed by the repetition of V as columns of the matrix.

Any coercion can now be built up by repeated use of this one simple function.

## A reshaping construct

Another construct which may be necessary to obtain conformity is the conceptual reshaping of data structures. Operations between arrays of different dimensions but with the same total number of elements are sometimes necessary. A good example is in the fast Fourier transform algorithm (§5.5.2), where it is simpler to treat a linear array of N elements as a variable three-dimensional array. This is illustrated in one of the programming examples given at the end of this section.

As much more emphasis is being placed on the shape of arrays, which must conform in expressions and assignments for example, it is more important to define the shape of array objects passed to subprograms. For example, a parameter and argument would then conform if only the shape or dimensionality of these objects was the same. Thus in FORTRAN, an array parameter to a subroutine should define the principal subarray of the argument passed. In this way a parametrised subset of the range in each dimension may be selected within the subprogram.

Having allowed the DIMENSION statement to define a dynamic range within the subprogram, a statement is required to change the shape of an array with respect to its initial declaration. For the sake of illustration we introduce the MAP statement, which has the format of a dimension statement but which can be considered as an executable statement, defining a remapping of a declared array object. It must be assumed that this mapping is one-to-one in order to give an exact definition.

For example, if we consider the dimension list n1, ..., np of the array object

A(n1, ..., np)

then this list defines the shape and mapping of A over an ordered set of \(\prod_{k=1}^p n_k\) data locations (not necessarily contiguous). An element from this set is located by providing an index list, i1, ..., ip, which is used to generate the mapping function fD, giving the element's position in the set:

\(f_D(i_1, ..., i_p) = i_1 + n_1(i_2 - 1) + ... + \prod_{k=1}^{p-1} n_k(i_p - 1)\).

The MAP statement would redefine this mapping function over the same ordered set of elements, by providing a MAP list m1, ..., mq in the MAP statement.

MAP A(m1, ..., mq)

This redefines the shape of A, so that given a new index list i1, ..., ip an element is selected from the set by the new mapping function fM:

\(f_M(i_1, ..., i_q) = i_1 + m_1(i_2 - 1) + ... + \prod_{k=1}^{q-1} m_k(i_q - 1)\).

It can be seen that the mapping is not completely defined unless

\(\prod_{k=1}^p n_k = \prod_{k=1}^q m_k\).

It should be noted that fD need not define a mapping over a contiguous set of storage locations. This is because the ordered set of elements, over which fD is defined, may also represent a mapping (reduction in range) of an array passed to a subprogram.

In a serial computer, these address mapping functions would merely be used for address calculation. However, on some parallel machines, remapping of physical data may actually be required in order to provide parallelism.

An example of the use of this MAP statement is given below; it reshapes a linear array into two dimensions.

```
DIMENSION A(N)
.
.
MAP A(N/2, 2)
.
.
```

It can be seen that the remapping of A is not completely defined if N is odd. The last element of A is undefined in the MAP statement, due to the truncation of integer division.

## (v) Expression indexing

By the introduction of parallelism into a language, expressions themselves have become array-valued objects, with a given shape. It may therefore be desirable to select from an expression using the same indexing techniques described earlier. This selection is only likely to be required with the use of the functional form and then only to avoid unnecessary assignment to temporary variables. Syntactically the selection can be performed by following the expression with a pair of brackets containing the required selector. Thus the expression is treated exactly as an array object. An example of this is given in the first programming example.

## (vi) Array assignment

The value of an array expression must at some stage be assigned to an array variable. The assignment like all other operations is elemental and, using the same arguments as for expression evaluation, the result of the expression must conform to the array variable. Again this conformity can be relaxed for the assignment of a scalar expression to an array variable, as this can be performed unambiguously. In order to obtain conformity at the assignment stage, all of the selection mechanisms described earlier may be used to selectively update an array variable.
