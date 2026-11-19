$$S^T S = (APD^{-1/2})^T(APD^{-1/2}) = D^{-1/2}P^T A^T APD^{-1/2} = D^{-1/2}DD^{-1/2} = I.$$

Hence, $S$ is sphered data, since the variance in every direction equals one. Recall in Section 6.3 that $AP$ is the data transformed so that the its coordinates are in terms of the data's principal components. Therefore, when we multiply $AP$ by $D^{-1/2}$ we are dividing each coordinate by the standard deviation of that coordinate.

**Example 6.6** Consider again the four data points $(0, 1), (0, -1), (1, 2), (3, 2)$ from Example 6.1. In that example we subtracted the mean of the data from each point and inserted them in the rows of a matrix

$$B = \begin{bmatrix} -1 & 0 \\ -1 & -2 \\ 0 & 1 \\ 2 & 1 \end{bmatrix}.$$

In Example 6.3. we computed

$$P = \begin{bmatrix} 1/\sqrt{2} & -1/\sqrt{2} \\ 1/\sqrt{2} & 1/\sqrt{2} \end{bmatrix} \quad \text{and} \quad D = \begin{bmatrix} 10 & 0 \\ 0 & 2 \end{bmatrix}.$$

Therefore, the sphered data will be

$$S = BPD^{1/2} = \begin{bmatrix} -1 & 0 \\ -1 & -2 \\ 0 & 1 \\ 2 & 1 \end{bmatrix} \begin{bmatrix} 1/\sqrt{2} & -1/\sqrt{2} \\ 1/\sqrt{2} & 1/\sqrt{2} \end{bmatrix} \begin{bmatrix} 10 & 0 \\ 0 & 2 \end{bmatrix}^{-1/2} = \begin{bmatrix} -\sqrt{5}/10 & 1/2 \\ -3\sqrt{5}/10 & -1/2 \\ \sqrt{5}/10 & 1/2 \\ 3\sqrt{5}/10 & -1/2 \end{bmatrix}.$$

One can easily check that $S^T S = I$.

**Example 6.7** Let's return to the data with mean $\vec{0}$ explored in Example 6.4. If $A$ is a matrix whose rows consist of the points in the data, we computed for the scatter matrix $A^T A$ that (approximately)

$$P = \begin{bmatrix} 0.0004 & -0.9596 & -0.2815 \\ 0.0004 & 0.2815 & -0.9596 \\ 1.0000 & 0.0003 & 0.0005 \end{bmatrix} \quad \text{and} \quad D = \begin{bmatrix} 0.03 & 0 & 0 \\ 0 & 2086.18 & 0 \\ 0 & 0 & 3093.84 \end{bmatrix}.$$

One can again check that $S^T S \approx I$. In Figure 6.12. we plot the original data versus the sphered data. We set the axes to have the same aspect ratio. As you can see the original data is very flat in the z direction, however after sphering we removed the flatness of the data.