+   - given two \( n \times n \) matrices \( A \) and \( B \) where \( n \) is power of two, compute \( C = AB \)

+   - approach based on divide and conquer

+   - partition \( A, B, \) and \( C \) into equally sized block matrices:
+   \( A = \begin{bmatrix} A_{1,1} & A_{1,2} \\ A_{2,1} & A_{2,2} \end{bmatrix}, \quad B = \begin{bmatrix} B_{1,1} & B_{1,2} \\ B_{2,1} & B_{2,2} \end{bmatrix}, \quad C = \begin{bmatrix} C_{1,1} & C_{1,2} \\ C_{2,1} & C_{2,2} \end{bmatrix} \)

+   - define (using only 7 matrix multiplications instead of 8):
+   \( M_1 = (A_{1,1} + A_{2,2})(B_{1,1} + B_{2,2}), \quad M_2 = (A_{2,1} + A_{2,2})B_{1,1}, \)
+   \( M_3 = A_{1,1}(B_{1,2} - B_{2,2}), \quad M_4 = A_{2,2}(B_{2,1} - B_{1,1}), \)
+   \( M_5 = (A_{1,1} + A_{1,2})B_{2,2}, \quad M_6 = (A_{2,1} - A_{1,1})(B_{1,1} + B_{1,2}), \)
+   \( M_7 = (A_{1,2} - A_{2,2})(B_{2,1} + B_{2,2}) \)

+   - can compute \( C \) as follows:
+   \( C_{1,1} = M_1 + M_4 - M_5 + M_7, \quad C_{1,2} = M_3 + M_5, \)
+   \( C_{2,1} = M_2 + M_4, \quad C_{2,2} = M_1 - M_2 + M_3 + M_6 \)

+   - Strassen's matrix multiplication algorithm optimal in cache-oblivious sense