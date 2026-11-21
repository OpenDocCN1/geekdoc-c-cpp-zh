example, there are three pairs of values opposite the diagonals, all of which are equal (the 2s, 9s, and 4s).

[ 1 2 9 ]
[ 2 5 4 ]
[ 9 4 6 ]

# PRACTICE 12.2

For the following matrices:

A       B       C
[4 3]   [1 2 3] [ 1 4 2 ]
[0 1]   [4 5 6] [ 0 1 3 ]
        [       ] [ 2 3 6 ]

Which are equal? Which are square?

For all square matrices:

+   - Calculate the trace.
+   - Which are symmetric?
+   - Which are diagonal?
+   - Which are lower triangular?
+   - Which are upper triangular?

# 12.1.3 Array operations

As we have seen in Chapter 5, operators that are applied term by term or element by element, implying that the matrices must be the same size, are sometimes referred to as array operations. These include addition, subtraction, multiplication, division, and exponentiation.

**Matrix addition** means adding two matrices element by element, which means they must be of the same size. In mathematical terms, this is written c_ij = a_ij + b_ij. In MATLAB, this is accomplished with the + operator. Similar to matrix addition, matrix subtraction means to subtract term by term, so in mathematical terms, c_ij = a_ij - b_ij. This could also be accomplished using a nested for loop in most languages, or by using the - (minus) operator in MATLAB.

**Scalar multiplication** means to multiply every element by a scalar (a number). This would also be accomplished using a nested for loop in most languages, or by using the * operator in MATLAB.

To multiply matrices element by element (which is *not* matrix multiplication!) in MATLAB, the .* operator is used, and the matrices must have the same dimensions. This is called array multiplication since it is an array operation (term by term).

```
>> A = [1:3:4 6];
>> B = [100 10 1; 10 100 1];
>> C = A .* B
C =
   100   20   3
   40  500   6
```