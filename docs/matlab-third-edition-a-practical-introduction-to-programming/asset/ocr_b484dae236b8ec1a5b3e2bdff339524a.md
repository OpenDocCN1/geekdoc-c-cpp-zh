# 2.4 MATRIX MULTIPLICATION

Matrix multiplication does not mean multiplying term by term; it is not an array operation. Matrix multiplication has a very specific meaning. First of all, to multiply a matrix A by a matrix B to result in a matrix C, the number of columns of A must be the same as the number of rows of B. If the matrix A has dimensions m x n, that means that matrix B must have dimensions n x something; we'll call it p.

We say that the **inner dimensions** (the ns) must be the same. The resulting matrix C has the same number of rows as A and the same number of columns as B (i.e., the **outer dimensions** m x p). In mathematical notation, \([A]_{m \times n} [B]_{n \times p} = [C]_{m \times p}\)

This only defines the size of C, not how to find the elements of C.

The elements of the matrix C are defined as the sum of products of corresponding elements in the rows of A and columns of B, or, in other words \(c_{ij} = \sum_{k=1}^{n} a_{ik} b_{kj}\)

In the following example, A is 2 x 3 and B is 3 x 4; the inner dimensions are both 3, so performing the matrix multiplication A*B is possible (note that B*A would not be possible). C will have as its size the outer dimensions 2 x 4. The elements in C are obtained using the summation just described. The first row of C is obtained using the first row of A and in succession the columns of B. For example, C(1,1) is 3*1+8*4+0*0 or 35. C(1,2) is 3*2+8*5+0*2 or 46. C(1,1) is 3*2+8*5+0*2 or 46.

\(\begin{bmatrix} 3 & 8 & 0 \\ 1 & 2 & 5 \\ 0 & 2 & 3 \end{bmatrix} * \begin{bmatrix} 1 & 2 & 3 & 1 \\ 4 & 5 & 1 & 2 \\ 0 & 2 & 3 & 0 \end{bmatrix} = \begin{bmatrix} 35 & 46 & 17 & 19 \\ 9 & 22 & 20 & 5 \end{bmatrix}\)

In MATLAB, the * operator will perform matrix multiplication:

```
>> A = [3 8 0; 1 2 5];
>> B = [1 2 3 1; 4 5 1 2; 0 2 3 0];
>> C = A*B
C =
   35   46   17   19
    9   22   20    5
```

# PRACTICE 2.4

When two matrices have the same dimensions and are square, both array and matrix multiplication can be performed on them. For the following two matrices perform A.*B, A*B, and B*A by hand and then verify the results in MATLAB.

A       B
[1 4]   [1 2]
[3 3]   [-1 0]