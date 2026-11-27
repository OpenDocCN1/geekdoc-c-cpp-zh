This latter basis has the important property that each basis element has a 1 in a position where the others have a 0. This property makes expressing other vectors in terms of the basis particularly easy, as Example 2.16 illustrates.

Remark. We could also have solved the preceding problem by interpreting the given vectors as the columns of a matrix B and reducing B. According to Theorem 2.2 on page 102, the pivot columns form a basis for the span. The difference between these two techniques is that the basis produced using Theorem 2.2 in Section 2.1 comes from the given set of vectors while bases produced using the nonzero rows theorem often have a particularly simple form, particularly if we reduce all the way to reduced echelon form.

# EXAMPLE 2.16

Express the first vector formula (2.22) of Example 2.15 as a linear combination of the vectors Y1, Y2, and Y3 from formula (2.25).

Solution. We seek scalars a, b, and c such that

```
[ 2 ]   [ 1 ]   [ 0 ]   [ 0 ]
[ 0 ] = a [ 0 ] + b [ 1 ] + c [ 0 ]
[ -1 ]    [ 0 ]     [ 0 ]     [ 1 ]
[ 2 ]     [ 3/2 ]   [ -1/4 ]  [ 1 ]
          [ 3/2 ]   [ -3/4 ]  [ 1 ]
```

Comparison of the first, second, and third entries on both sides of this equation shows a = 2, b = 0, and c = -1. The reader may check that for the stated values of a, b, and c, the other entries are also equal.

Now, lets consider the process of eliminating linearly dependent equations one at a time. Eliminating linearly dependent equations corresponds to eliminating linearly dependent rows of the augmented matrix. This process eventually produces a basis for the row space. Thus, the final number of equations is just the dimension of the row space, which is the same as the number of nonzero rows in any echelon form of the augmented matrix. In Section 1.3, we defined the rank of a system of equations to be the number of equations left after linearly dependent equations have been eliminated. Here is a much better way of saying this:

Definition 2.6 The rank of a matrix A is the dimension of the row space. It is computable as the number of nonzero rows in any echelon form of the matrix.

Theorem 2.2 on page 102 proves that the dimension of the column space of A also equals the number of nonzero rows in an echelon form of A. Thus, we have proved the following result, which is one of the most important in linear algebra.