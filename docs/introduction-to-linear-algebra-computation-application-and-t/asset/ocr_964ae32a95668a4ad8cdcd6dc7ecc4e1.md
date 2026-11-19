A = \begin{bmatrix} -2 & 0 \\ -2 & -1 \\ 0 & -2 \\ -1 & -2 \end{bmatrix} \quad \text{and} \quad \bar{a} = (A^T A)^{-1} A^T B = \begin{bmatrix} -5/13 \\ -5/13 \end{bmatrix} .

Therefore, the separating line is [-5/13, -5/13] \(\cdot\) [x, y] = 0 or y = -x, which leads to the same solution found for the Fisher LDF in Example 6.9. There is a reason for this which will be explained shortly.

Next, we will find an MSE LDF that does not have to go through the origin by looking at augmented feature space. We form the augmented classes \(\tilde{C}_1 = \{ (-2, 0, 1), (-2, -1, 1) \}\) and \(\tilde{C}_2 = \{ (0, 2, 1), (1, 2,1) \}\), again, we will set \(b_1 = b_2 = b_3 = b_4 = 1\). Now \(-\tilde{C}_2 = \{ (0, -2, -1), (-1, -2, -1) \}\), so we form the matrix

A = \begin{bmatrix} -2 & 0 & 1 \\ -2 & -1 & 1 \\ 0 & -2 & -1 \\ -1 & -2 & -1 \end{bmatrix} \quad \text{and} \quad \bar{a} = (A^T A)^{-1} A^T B = \begin{bmatrix} -5/13 \\ -5/13 \\ 0 \end{bmatrix} .

Therefore, the separating plane (and line) is [-5/13, -5/13, 0] \(\cdot\) [x, y, z] = 0 or y = -x

The following result (proof omitted) explains the connection between the Fisher LDF and MSE LDF.

**Theorem 6.3** Let \(C_1\) and \(C_2\) be two classes of size \(n_1\) and \(n_2\), respectively. Set \(n = n_1 + n_2\). The Fisher LDF is a special case of an MSE LDF with the following values of \(b_1, b_2, \dots, b_n\):

\overbrace{\frac{n_1}{n}, \dots, \frac{n_1}{n}}^{n_1 \text{ times}}, \overbrace{\frac{n_2}{n}, \dots, \frac{n_2}{n}}^{n_2 \text{ times}}

This explains why in Example 6.13 we obtained the same results as the Fisher LDF, since when the classes are equal in size, the values of \(b_i\) will all be equal.

**Example 6.14** Let's consider an example with the classes not of the same size. Let \(C_1 = \{ (-2, 0), (-2, -1) \}\) and \(C_2 = \{ (0, 2), (1, 2), (2, 2) \}\). Then \(\tilde{C}_1 = \{ (-2, 0, 1), (-2, -1, 1) \}\), \(C_2 = \{ (0, 2, 1), (1, 2, 1), (2, 2, 1) \}\) and \(-\tilde{C}_2 = \{ (0, -2, -1), (-1, -2, -1), (-2, -2, -1) \}\). First, we will compute the MSE LDF with all the \(b_i = 1, (i = 1, 2, 3, 4, 5)\). We form the matrix

A = \begin{bmatrix} -2 & 0 & 1 \\ -2 & -1 & 1 \\ 0 & -2 & -1 \\ -1 & -2 & -1 \\ -2 & -2 & -1 \end{bmatrix} \quad \text{and} \quad \bar{a} = (A^T A)^{-1} A^T B = \begin{bmatrix} -18/107 \\ -60/107 \\ 35/107 \end{bmatrix} .