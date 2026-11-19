# 4.1 Greatest Lower Bound and Least Upper Bound

Let \(\mathbb{R}\) denote the set of real numbers and let \(|x|\) denote the *absolute value* of \(x\). The following notation will be used for positive and strictly positive real numbers

\(\mathbb{R}_+ \stackrel{\text{def}}{=} \{x \in \mathbb{R} : x \ge 0\} \quad \text{and} \quad \mathbb{R}_+^{+\text{def}} \{x \in \mathbb{R} : x > 0\}\)

and the notation \(\overline{\mathbb{R}} = \mathbb{R} \cup \{ \pm \infty \}\) for the *extended real numbers*.

# Definition 4.1.

Let \(\emptyset \neq A \subset \mathbb{R}\).

+   (a) \(b^0 \in \mathbb{R}\) is a *least upper bound* of *A* if

+   (i) \(b^0\) is an upper bound of *A* and

+   (ii) for all upper bounds *M* of *A*, we have \(b^0 \le M\).

The least upper bound \(b^0\) of *A* is unique and is denoted sup *A*. If *A* is not bounded above, set sup \(A = +\infty\).

+   (b) \(b_0 \in \mathbb{R}\) is a *greatest lower bound* of *A* if

+   (i) \(b_0\) is a lower bound of *A* and

+   (ii) for all lower bounds *m* of *A*, we have \(b_0 \ge m\).

The greatest lower bound \(b_0\) of *A* is unique and is denoted inf *A*. If *A* is not bounded below, set inf \(A = -\infty\).

# Remark 4.1.

+   (i) When \(A \neq \emptyset\), we always have \(-\infty \le \inf A \le \sup A \le +\infty\). By definition, \(\sup A \in \mathbb{R}\) if and only if *A* is bounded above and \(\inf A \in \mathbb{R}\) if and only if *A* is bounded below.

+   (ii) When \(A = \emptyset\), we write by convention sup \(A = -\infty\) and inf \(A = +\infty\). At first sight it might be shocking to have sup *A* < inf *A*, but, from a mathematical point of view, it is the right choice since sup *A* < inf *A* if and only if \(A = \emptyset\) or, equivalently, sup \(A \ge\) inf *A* if and only if \(A \neq \emptyset\).

We shall often use the following equivalent conditions.

# THEOREM 4.1.

Let \(\emptyset \neq A \subset \mathbb{R}\).

+   (a) \(b^0\) is the least upper bound of *A* if and only if

+   (i) \(b^0\) is an upper bound of *A* and

+   (ii') for all *M* such that \(b^0 > M\), there exists \(x_0 \in A\) such that \(b^0 \ge x_0 > M\).

+   (b) \(b_0\) is the greatest lower bound of *A* if and only if

+   (i) \(b_0\) is a lower bound of *A* and

+   (ii') for all *m* such that \(b_0 < m\), there exists \(x_0 \in A\) such that \(b_0 \le x_0 < m\).

+   (c) sup \(A = +\infty\) if and only if, for all \(M \in \mathbb{R}\), there exists \(x_0 \in A\) such that \(x_0 > M\).

+   (d) inf \(A = -\infty\) if and only if, for all \(m \in \mathbb{R}\), there exists \(x_0 \in A\) such that \(x_0 < m\).