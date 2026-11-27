In \(\mathbb{R}^2\), rotation preserves angles as well as lengths. There is a sense in which multiplication by general orthogonal matrices also preserve angles. From formula (6.8) on page 310, the angle \(\phi\) between two nonzero vectors \(X\) and \(Y\) in \(\mathbb{R}^n\) is defined by

\(\cos \phi = \frac{X \cdot Y}{|X||Y|}\) (6.60)

Let \(A\) be an \(n \times n\) orthogonal matrix and let \(X' = AX\) and \(Y' = AY\). The angle \(\phi'\) between \(X'\) and \(Y'\) satisfies

\(\cos \phi' = \frac{X' \cdot Y'}{|X'||Y'|}\)

Since \(|X| = |X'|\) and \(|Y| = |Y'|\), we see that \(\cos \phi' = \cos \phi\) if and only if \(X \cdot Y = X' \cdot Y'\). The following theorem proves this equality.

**Theorem 6.18** (Preservation of Angles Theorem). Suppose that \(A\) is an orthogonal \(n \times n\) matrix. Then, for all \(X\) and \(Y\) in \(\mathbb{R}^n\),

\(AX \cdot AY = X \cdot Y\)

_Proof._ From the law of cosines [formula (6.6) on page 310]

\(2(X \cdot Y) = |X|^2 + |Y|^2 - |X - Y|^2\) (6.61)

Hence,

\(2(AX \cdot AY) = |AX|^2 + |AY|^2 - |AX - AY|^2 = |X|^2 + |Y|^2 - |X - Y|^2 = 2(X \cdot Y)\)

proving our theorem.

In the \(2 \times 2\) case, the orthogonal matrices are easy to describe. Let \(A\) be some \(2 \times 2\) orthogonal matrix and let \(I_1 = [1, 0]^t\) and \(I_2 = [0, 1]^t\). The vectors \(I_1\) and \(I_2\) have length 1 and are perpendicular to each other. The vectors \(A_1 = AI_1\) and \(A_2 = AI_2\) are the columns of \(A\). From the orthogonality of \(A\) and the preservation of angles theorem, \(A_1\) and \(A_2\) also have length 1 and are perpendicular to each other. In particular, the \(A_i\) represent points on the unit circle.

Let

\(A_1 = \begin{bmatrix} \cos \theta \\ \sin \theta \end{bmatrix}\)