and

\( A_{22} = \left( \begin{array}{ c } 2 \end{array} \right) \).

Similarly we would partition B and C into blocks of a compatible size to A ("compatible" to be explained shortly),

\( B = \left( \begin{array}{ c c } B_{11} & B_{12} \\ B_{21} & B_{22} \end{array} \right) \)

and

\( C = \left( \begin{array}{ c c } C_{11} & C_{12} \\ C_{21} & C_{22} \end{array} \right) ,\)

with for example

\( B_{21} = \left( \begin{array}{ c c } 1 & 1 \end{array} \right) \).

The key point is that matrix multiplication still works if we pretend that those submatrices are numbers. The matrices A, B and C would all be thought of as of "2 x 2" size, in which case we would have for example

\( C_{11} = A_{11}B_{11} + A_{12}B_{21},\)

(In that expression on the right, we are still treating \(A_{11}\) etc. as matrices, even though we got the equation by pretending they were numbers.)

The reader should verify this really is correct as matrices, i.e., the computation on the right side really yields a matrix equal to \(C_{11}\). You can see now what kind of compatibility is needed. For instance, the number of rows in \(B_{11}\) must match the number of columns in \(A_{11}\) and so on.

# 12.2 Example: Snowdoop Approach

Suppose we wish to compute the matrix product \(AB\). In the Snowdoop context, the multiplier \(A\) may be stored in chunks at various nodes. Or, another situation might be one in which we wish to use a GPU but \(A\) is too large to fit in the GPU's memory. In that case again we may wish to