such a way that the dominant eigenvalue \(\rho\) of \(A^p\) is simple, then there exists an eigenvalue \(\lambda\) of \(A\), such that \(\lambda^p = \rho\) and the associated eigenspace has dimension 1.

PROOF OF THEOREM 1.13. We begin by noting that if all the coefficients of matrix \(A\) are strictly positive, then for every \(x \neq 0\) whose components are non-negative the components of \(Ax\) are strictly positive. (The reciprocal statement is also true: if \(A\) has this property, then by applying \(A\) to the vectors of the canonical basis, we show that the coefficients \(A_{k,j}\) of \(A\) are strictly positive). We introduce the sets

\(\mathcal{C} = \{x = (x_j)_{1 \le j \le n} \in \mathbb{R}^n, \text{ such that } x_j \ge 0 \text{ for all } j \in \{1, ..., n\}\},\)

\(\mathcal{E} = \{t \ge 0, \text{ such that there exists } x \in \mathcal{C} \setminus \{0\} \text{ satisfying } Ax - tx \in \mathcal{C}\}.\)

We will employ the following observations:

+   - The set \(\mathcal{E}\) contains at least 0 by assumption on \(A\). Then, by denoting \(e\) the vector for which all components are equal to 1, \(Ae\) has strictly positive coordinates, and for a sufficiently small \(\varepsilon > 0\), we have \(Ae - \varepsilon e \in \mathcal{C}\), so \(\varepsilon \in \mathcal{E}\). For example,

\(\varepsilon = \frac{1}{2} \min_{k \in \{1, ..., n\}} \sum_{j=1}^n a_{k,j} > 0\)

works. Therefore, \(\mathcal{E}\) is not reduced to \(\{0\}\).

+   - Let \(t \in \mathcal{E}, x \in \mathcal{C} \setminus \{0\}\), such that \(Ax - tx \in \mathcal{C}\), and let \(t' \in [0, t]\). Therefore, \(Ax - t'x = Ax - tx + (t - t')x \in \mathcal{C}\) because \(t - t' \ge 0\), and the coordinates of \(x\) are non-negative. This ensures that \(t' \in \mathcal{E}\), and \(\mathcal{E}\) is therefore an interval.

+   - Let \(x \in \mathcal{C} \setminus \{0\}\). Since \(a_{k,j}\) and \(x_j\) are non-negative, we get

\(0 \le Ax \cdot e = \sum_{k=1}^n \sum_{j=1}^n a_{k,j} x_j = \sum_{j=1}^n \left( \sum_{k=1}^n a_{k,j} \right) x_j\)

\(\le \left( \max_{m \in \{1, ..., n\}} \sum_{k=1}^n a_{k,m} \right) \sum_{j=1}^n x_j = \left( \max_{m \in \{1, ..., n\}} \sum_{k=1}^n a_{k,m} \right) x \cdot e,\)

where \(x \cdot e > 0\). Let \(t \in \mathcal{E}\) and \(x \in \mathcal{C} \setminus \{0\}\), such that \(Ax - tx \in \mathcal{C} \setminus \{0\}\). Therefore, \((Ax - tx) \cdot e \ge 0\), that is to say, \(tx \cdot e \le Ax \cdot e\). It follows that

\(0 \le t \le \max_{j \in \{1, ..., n\}} \sum_{k=1}^n a_{k,j}\)

and \(\mathcal{E}\) is therefore bounded.