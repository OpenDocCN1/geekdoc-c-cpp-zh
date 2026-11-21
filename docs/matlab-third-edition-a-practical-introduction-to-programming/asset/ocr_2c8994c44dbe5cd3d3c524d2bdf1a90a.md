Some operations are easier to do a matrix (in particular, if it is really large) is partitioned into blocks. Partitioning into blocks also allows utilization of grid computing or parallel computing, where the operations are spread over a grid of computers.

For example, if A = \(\begin{pmatrix} 1 & -3 & 2 & 4 \\ 5 & 0 & 0 & 1 \\ -2 & 1 & 5 & -3 \\ -1 & 3 & 1 & 2 \end{pmatrix}\), it can be partitioned into \(\begin{pmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{pmatrix}\)

where A\(_{11}\) = \(\begin{pmatrix} 1 & -3 \\ 2 & 5 \end{pmatrix}\), A\(_{12}\) = \(\begin{pmatrix} 2 & 4 \\ 0 & 1 \end{pmatrix}\), A\(_{21}\) = \(\begin{pmatrix} -2 & 1 \\ -1 & 3 \end{pmatrix}\), A\(_{22}\) = \(\begin{pmatrix} 5 & -3 \\ 1 & 2 \end{pmatrix}\).

If B is the same size, B = \(\begin{pmatrix} 2 & 1 & -3 & 0 \\ 1 & 4 & 2 & -1 \\ 0 & -1 & 5 & -2 \\ 1 & 0 & 3 & 2 \end{pmatrix}\). Partition it into \(\begin{pmatrix} B_{11} & B_{12} \\ B_{21} & B_{22} \end{pmatrix}\).

+   43. Create the matrices A and B, and partition them in MATLAB. Show that matrix addition, matrix subtraction, and scalar multiplication can be performed block-by-block, and concatenated for the overall result.

+   44. For matrix multiplication using the blocks

A * B = \(\begin{pmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{pmatrix} \begin{pmatrix} B_{11} & B_{12} \\ B_{21} & B_{22} \end{pmatrix} = \begin{pmatrix} A_{11}.B_{11} + A_{12}.B_{21} & A_{11}.B_{12} + A_{12}.B_{22} \\ A_{21}.B_{11} + A_{22}.B_{21} & A_{21}.B_{12} + A_{22}.B_{22} \end{pmatrix}\)

Perform this in MATLAB for the given matrices.