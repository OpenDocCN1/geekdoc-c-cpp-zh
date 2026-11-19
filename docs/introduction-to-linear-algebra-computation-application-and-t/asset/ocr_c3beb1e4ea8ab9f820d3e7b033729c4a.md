\(\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} a \\ \frac{1}{3}(a + b) \end{bmatrix} \xrightarrow{-R_2 + R_1} \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} \frac{2}{3}a - \frac{1}{3}b \\ \frac{1}{3}a + \frac{1}{3}b \end{bmatrix}.\)

Hence, the coordinates are \(a_1 = \frac{2}{3}a - \frac{1}{3}b\) and \(a_2 = \frac{1}{3}a + \frac{1}{3}b\). Now Lemma 4.3.ii defines \(T\) by

\(T(a + bx) = \left(\frac{2}{3}a - \frac{1}{3}b\right)[1, 1, 0] + \left(\frac{1}{3}a + \frac{1}{3}b\right)[0, 1, -1] = \left[\frac{2}{3}a - \frac{1}{3}b, a, -\frac{1}{3}a - \frac{1}{3}b\right].\)

Just to reassure ourselves, let's check that \(T(v_1) = w_1\).

\(T(v_1) = T(1 - x) = \left[\frac{2}{3}(1) - \frac{1}{3}(-1), (1), -\frac{1}{3}(1) - \frac{1}{3}(-1)\right] = [1, 1, 0].\)

Lemma 4.3 allows us to make the following definition.

**Definition 4.5** Let \(V\) and \(W\) be vector spaces, \(B_1 = (v_1, ..., v_n)\) be an ordered basis for \(V\), \(B_2 = (w_1, ..., w_m)\) be an ordered basis for \(W\) and \(T \in L(V, W)\). The **matrix representation** of \(T\) with respect to \(B_1\) and \(B_2\) is an \(m \times n\) matrix of the form

\([(T(v_1))_{B_2} \cdots (T(v_n))_{B_2}]\) represented in columns.

A useful notation for this matrix is the descriptive

\([T]_{B_1}^{B_2} = [(T(v_1))_{B_2} \cdots (T(v_n))_{B_2}].\)

This matrix captures, or encodes, the essential information of a linear transformation. Indeed, as we shall see, one can recover the definition of a linear transformation from this matrix. Lemma 4.3 assures us that, once we specify ordered bases, each linear transformation has its own unique matrix representation and, in addition, a matrix of the appropriate dimensions (i.e. \(dim(W) \times dim(V)\)), when viewed as a matrix representation of a linear transformation, is describing a specific linear transformation. It's quite remarkable that a finite set of numbers set in an array can completely describe a linear transformation. As we shall later see, there are much more remarkable things occurring with this matrix representation. Note the following shorthand notation: If \(V\) is a vector space with ordered basis \(B\), and \(T \in L(V)\), then we write \([T]_B\) for the matrix representation \([T]_B^B\).

**Example 4.17** Let's find such a matrix representation in a specific setting. Consider the linear transformation \(T \in L(\mathbb{R}^2, P_2)\) defined by

\(T[a, b] = (a + b) + (a - b)x + (b - a)x^2.\)