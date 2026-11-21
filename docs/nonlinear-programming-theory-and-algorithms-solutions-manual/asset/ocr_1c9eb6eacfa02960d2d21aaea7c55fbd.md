D2: Maximize \( u_2 \)
subject to \( u_2 \le 2\overline{x}_1 + 3\overline{x}_2 \leftarrow y_1 \)
\( u_2 \le 4\overline{x}_1 + 2\overline{x}_2 \leftarrow y_2 \)
\( u_2 \le 3\overline{x}_1 + \overline{x}_2 \leftarrow y_3 \)

We can formulate an LCP as in Part (a) and use the complementary pivoting algorithm to determine an equilibrium pair. However, assuming that \(\overline{x} > 0\), we get by complementary slackness from D1 that \(u_1 = 3\overline{y}_1 + 2\overline{y}_2 + 3\overline{y}_3 = \overline{y}_1 + 3\overline{y}_2 + \overline{y}_3\), which together with \(\overline{y}_1 + \overline{y}_2 + \overline{y}_3 = 1\) gives \(\overline{y}_1 = 1/3\) and \((\overline{y}_2 + \overline{y}_3) = 2/3\). It can be verified that \(\overline{y} > 0\) gives a contradiction from D2. However, putting \(\overline{y}_2 = 0\), we get \((\overline{y}_1, \overline{y}_2, \overline{y}_3) = (\frac{1}{3}, 0, \frac{2}{3})\) and \(u_1 = 3\), which by complementary slackness in D2 and primal feasibility in P1 yields \(u_2 = 2\overline{x}_1 + 3\overline{x}_2 = 3\overline{x}_1 + \overline{x}_2\) and \(\overline{x}_1 + \overline{x}_2 = 1\), i.e., \((\overline{x}_1, \overline{x}_2) = (\frac{2}{3}, \frac{1}{3})\), with \(\overline{u}_2 = \frac{7}{3}\). Now, it can be verified that \((\overline{x}_1, \overline{x}_2) = (\frac{2}{3}, \frac{1}{3})\), \(\overline{u}_1 = 3\), \((\overline{y}_1, \overline{y}_2, \overline{y}_3) = (\frac{1}{3}, 0, \frac{2}{3})\), \(\overline{u}_2 = \frac{7}{3}\) satisfy the primal-dual optimality conditions associated with the pair of problems (P1, D1) and (P2, D2). Thus, this yields an equilibrium pair for the given bimatrix game.

11.18 a. Suppose that the matrix \(\begin{bmatrix} H & A' \\ A & 0 \end{bmatrix}\) is singular. Then there exists a nonzero vector \([x' \ y']\), where \(x \in R^n\) and \(y \in R^m\), such that

\(Hx + A'y = 0 \quad (1)\)
\(Ax = 0 \quad (2)\)

Premultiplying (1) by \(x'\) and (2) by \(y'\), we obtain

\(x'Hx + x'A'y = 0\)
\(y'Ax \quad = 0, \text{i.e., } x'A'y = 0,\)

which yields \(x'Hx = 0\). Now, if x = 0 then \(y \neq 0\), but (1) gives \(y=0\) via \(A'y = 0\) since \(A'\) has full column rank, a contradiction. Hence, x