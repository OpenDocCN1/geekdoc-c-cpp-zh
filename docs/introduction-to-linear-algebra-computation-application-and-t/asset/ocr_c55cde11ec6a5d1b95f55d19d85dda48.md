![](bbox=[0.21, 0.06, 0.79, 0.47])

Figure 6.21 Illustration of algorithm for finding a separating LDF not passing through the origin.

# ## 6.9 MINIMAL SQUARE ERROR LINEAR DISCRIMINANT FUNCTION

The Minimal Square Error Linear Discriminant Function (MSE LDF) will give us another application of best approximating an overdetermined system. Recall that a separating LDF with nomal vector \(\vec{a}\) will have the property that \(\vec{a} \cdot \vec{x} > 0\) for all \(\vec{x} \in C_1 \cup -C_2\) in normalized feature space and such an \(\vec{a}\) is not unique in general. We can pin down \(\vec{a}\) to be unique if we add the following conditions: Suppose \(C_1 \cup -C_2 = \{ \vec{x}_1, \vec{x}_2, \dots, \vec{x}_n \}\). The conditions we will add are

\(\vec{a} \cdot \vec{x}_i = b_i, \quad \text{a fixed positive number}, \quad i = 1, 2, \dots, n.\)

If we let \(A\) be the matrix whose rows are \(\vec{x}_1, \vec{x}_2, \dots, \vec{x}_n\) and \(B\) a column vector with entries \(b_1, b_2, \dots, b_n\), then \(\vec{a}\) is a solution to \(AX = B\). In general this linear system will be overdetermined, so we will choose \(\vec{a}\) to be the best approximation to a solution to \(AX = B\), i.e. \(\vec{a} = (A^T A)^{-1} A^T B\).

**Example 6.13** _Consider again the classes_ \(C_1 = \{ (-2, 0), (-2, -1) \}\) _and_ \(C_2 = \{ (0, 2), (1, 2) \}\) _from Example 6.8. First, we will find an MSE LDF through the origin. Let’s choose_ \(b_1 = b_2 = b_3 = b_4 = 1\) _for our MSE LDF. Now_ \(-C_2 = \{ (0, -2), (-1, -2) \}\)_, so we form the matrix_