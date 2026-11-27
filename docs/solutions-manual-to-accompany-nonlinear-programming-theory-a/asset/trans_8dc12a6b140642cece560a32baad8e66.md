

## 7.1

- a. 令 \(\alpha(x) = x^2\)，并令 \(C\) 为练习中定义的映射，则有：

if \(x \in [-1, 1]\), then \(y = C(x) = x\), and hence, \(\alpha(y) = \alpha(x)\);

if \(x < -1\), then \(y = C(x) = x + 1\), and hence, \(\alpha(y) = (x+1)^2 < x^2 = \alpha(x)\);

if \(x > 1\), then \(y = C(x) = x - 1\), and hence, \(\alpha(y) = (x-1)^2 < x^2 = \alpha(x)\).

Evidently, the map \(B\) is closed over \((-\infty, 0) \cup (0, \infty)\), and moreover, if \(x \neq 0\) and \(y = B(x)\), then \(y = \frac{x}{2}\), and hence \(\alpha(y) = \frac{x^2}{4} < x^2 = \alpha(x)\). Thus, both the maps \(C\) and \(B\) satisfy all the assumptions of Theorem 7.3.4.

- (b) For any \(x\) we have \(A(x) = C(B(x)) = C(\frac{x}{2})\), which by the definition of the map \(C\) means that the map \(A(x)\) is as given in Part (b) of this exercise. However, the composite map \(A\) is not closed at \(x = -2\) and at \(x = 2\). To see this, let \(x_n = -2 - \frac{1}{n}, \forall n\). Then \(x_n \to -2\), and \(y_n = A(x_n) = -\frac{1}{2n}\) with \(y_n \to 0\). But \(0 \notin A(-2) = -1\). Similarly, let \(x_n = 2 + \frac{1}{n}, \forall n\). Then \(x_n \to 2\), and \(y_n = A(x_n) = \frac{1}{2n}\) with \(y_n \to 0\), but \(0 \notin A(2) = 1\).

- c. If the starting point \(x_0 \in [-2, 2]\), then for each \(k\) we have \(x_k \in [-2, 2]\), and thus \(x_{k+1} = \frac{x_k}{2}\), which yields \(\{x_k\} \to 0\). If the starting point \(x_0 < -2\), then there exists an integer \(K \ge 0\) such that if \(k \le K\), then \(x_k < -2\), and if \(k > K\), then \(x_k \in [-2, 2]\). This means that except for a finite number of elements, all elements of the sequence \(\{x_k\}\) are in the interval \([-2, 2]\), and thus from above, we have that for \(k > K\), \(x_{k+1} = \frac{x_k}{2}\), and so \(\{x_k\} \to 0\). A similar argument can be used to show that if \(x_0 > 2\), then we still obtain \(\{x_k\} \to 0\).

## 7.2

- a. \(A\) is closed for this case. To see this, let \(\{x_n\} \to \overline{x}\) and let \(\{y_n\} \to \overline{y}\) where \(x_n^2 + y_n^2 \le 2, \forall n\). Thus in the limit, we get \(\overline{x}^2 + \overline{y}^2 \le 2\). Hence, \(\overline{y} \in A(\overline{x})\), and so \(A\) is closed.

- b. Let \(\{x_n\} \to \overline{x}\) and let \(\{y_n\} \to \overline{y}\) where \(x'_n y_n \le 2, \forall n\). Thus, taking limits in the latter inequality, we get \(\overline{x}' \overline{y} \le 2\), and so \(\overline{y} \in A(\overline{x})\). Thus, \(A\) is closed.

- c. Let \(\{x_n\} \to \overline{x}\) and let \(\{y_n\} \to \overline{y}\) where \(\left\| y_n - x_n \right\| \le 2, \forall n\). Hence, taking limits as \(n \to \infty\), we get \(\left\| \overline{y} - \overline{x} \right\| \le 2\), or that \(\overline{y} \in A(\overline{x})\). Thus, \(A\) is closed.

- d. Consider the sequences \(\{x_n\} = \{ \frac{1}{n} \}\) and \(\{y_n\} = \sqrt{1 - \frac{1}{n^2}}\). Then \(\{x_n\} \to 0^+\), \(\{y_n\} \to 1\), with \(\frac{x_n^2 + y_n^2}{n} = 1, \forall n\), i.e., \(y_n \in A(x_n), \forall n\). However, in the limit, \(1 \notin A(0) = [-1, 0]\). Thus \(A\) is not closed at \(x = 0\).

## 7.3

Let \(Y\) denote the set \(\{y : By = b, y \ge 0\}\). We need to show that for any sequence \(\{x_k\}\) convergent to \(\overline{x}\), if for each \(k\), \(y_k\) is an optimal solution to the problem: minimize \(x'_k y\) subject to \(y \in Y\), and \(\{y_k\} \to \overline{y}\), then \(\overline{y}\) solves the problem: minimize \(\overline{x}' y\) subject to \(y \in Y\).

Note that for each \(k\) we have

\(y_k \in Y\) (1)

and

\(x'_k y_k \le x'_k y\) for all \(y \in Y\). (2)

Since \( Y \) is closed, (1) implies that \( \bar{y} \in Y \). Moreover, taking the limit of the inequality in (2) as \( k \to \infty \) for any fixed \( y \in Y \), we get that \( \bar{x}^T \bar{y} \le \bar{x}^T y \) for all \( y \in Y \). Thus, \( \bar{y} \) solves the problem to minimize \( \{\bar{x}^T y : y \in Y\} \). \(\square\)

## 7.6

It needs to be shown that for any sequences \(\{x_k\}\) and \(\{v_k\}\), if

- 1. \( x_k \in X \), with \( x_k \to \bar{x} \),

- 2. \( v_k \in C(x_k), \forall k \), with \( v_k \to \bar{v} \),

then \( \bar{v} \in C(\bar{x}) \). By the definition of the map \( C \), \( v \in C(x) \) for \( x \in X \) means that there exist vectors \( a \in A(x) \) and \( b \in B(x) \) such that \( v = a + b \). Hence, what needs to be shown is that under the given assumptions, we have \( \bar{v} = \bar{a} + \bar{b} \), where \( \bar{a} \in A(\bar{x}) \), and \( \bar{b} \in B(\bar{x}) \), where \( \bar{x} \in X \).

Since \( v_k \in C(x_k), \forall k \), we have that for each \( k \), there exist \( a_k \in A(x_k) \) and \( b_k \in B(x_k) \) such that \( v_k = a_k + b_k \). Since \( Y \) is compact with \(\{a_k\} \subseteq Y\) and \(\{b_k\} \subseteq Y\), there exists a subsequence indexed by \( K \) such that \(\{a_k\}_K \to \bar{a}\) and \(\{b_k\}_K \to \bar{b}\). Since \( A \) and \( B \) are closed, we thus have that \( \bar{a} \in A(\bar{x}) \) and \( \bar{b} \in B(\bar{x}) \). Moreover, taking limits as \( k \to \infty \), \( k \in K \), we get \(\{v_k\}_K \to \bar{a} + \bar{b} \). But the entire sequence \(\{v_k\} \to \bar{v}\) by assumption. Hence, \( \bar{v} = \bar{a} + \bar{b} \), where \( \bar{a} \in A(\bar{x}) \), \( \bar{b} \in B(\bar{x}) \), and \( \bar{x} \in X \) (since \( X \) is closed).

## 7.7

We show that for any sequence \(\{(x_n, z_n^*)\} \to (\bar{x}, \bar{z})\), and \( y_n \in A(x_n, z_n^*) \) for each \( n \) with \(\{y_n\} \to \bar{y}\), we have that \( \bar{y} \in A(\bar{x}, \bar{z}) \). The proof below is general for any vector norm in the sense that it does not use any specific type of vector norm.

By the definition of \( y_n \), we have

\( y_n = \lambda_n x_n + (1 - \lambda_n) z_n^*, \text{ where } \lambda_n \in [0,1] \text{ is such that} \)

\( \|y_n\| \le \|\lambda_n x_n + (1 - \lambda) z_n\| \text{ for any } \lambda \in [0,1]. \)

Note that the sequence \(\{\lambda_n\}\) is bounded, and hence it must have a convergent subsequence. For notational simplicity and without loss of generality, assume that the sequence \(\{\lambda_n\}\) itself converges, and let \(\overline{\lambda}\) denote its limit. Then we can directly evaluate the limit \(\overline{y}\) of \(\{y_n\}\), that is \(\overline{y} = \overline{\lambda} \overline{x} + (1-\overline{\lambda}) \overline{z}\). It remains to show that \(\left\| \overline{y} \right\| \le \left\| \lambda \overline{x} + (1-\lambda) \overline{z} \right\|\) for any \(\lambda \in [0,1]\). For this purpose, note that for each \(n\) we have

\(\left\| y_n \right\| \le \left\| \lambda(x_n - \overline{x}) + (1-\lambda)(z_n - \overline{z}) + \lambda \overline{x} + (1-\lambda) \overline{z} \right\|\) for any \(\lambda \in [0,1]\).

By the Cauchy-Schwartz property of vector norms \(\left\| \cdot \right\|\), we thus obtain that, for each $n$, \(\left\| y_n \right\| \le \left\| \lambda(x_n - \overline{x}) \right\| + \left\| (1-\lambda)(z_n - \overline{z}) \right\| + \left\| \lambda \overline{x} + (1-\lambda) \overline{z} \right\|\) for any \(\lambda \in [0,1]\). Finally, by taking the limit as \(n \to \infty\) we obtain

\(\left\| \overline{y} \right\| \le \left\| \lambda \overline{x} + (1-\lambda) \overline{z} \right\|\) for any \(\lambda \in [0,1]\), which completes the proof. \(\square\)

## 7.8

We need to show that for any sequence \(\{x_n, z_n\} \to (\overline{x}, \overline{z})\), if \(\{y_n\} \to \overline{y}\), where for each $n$, $y_n$ satisfies

\(\left\| y_n - x_n \right\| \le z_n \text{ and } \left\| y_n \right\| \le \left\| w \right\|\) for any $w$ such that \(\left\| w - x_n \right\| \le z_n\), then

\(\left\| \overline{y} - \overline{x} \right\| \le \overline{z}\) (1)

and

\(\left\| \overline{y} \right\| \le \left\| w \right\|\) for any $w$ such that \(\left\| w - \overline{x} \right\| \le \overline{z}\). (2)

Since \(\left\| y_n - x_n \right\| \le z_n, \forall n\), taking limits as \(n \to \infty\), we have that (1) holds true. Hence, we need to establish (2). Note that we can assume that \(z_n \ge 0, \forall n\). In case \(\overline{z} = 0\), then (1) implies that \(\overline{y} = \overline{x}\) and any $w$ satisfying \(\left\| w - \overline{x} \right\| \le \overline{z}\) must also yield $w = \overline{x}$, and so (2) holds. Thus, suppose that \(\overline{z} > 0\). Now, by the definition of $y_n$, it follows that

\(y_n \text{ solves } \min \frac{1}{2} \left\| w \right\|^2 : \frac{1}{2} \left\| w - x_n \right\|^2 \le \frac{z_n^2}{2}, \forall n.\) (3)

Since the KKT conditions are necessary and sufficient for the problem in (3) (with Slater’s constraint qualification holding for $n$ large

