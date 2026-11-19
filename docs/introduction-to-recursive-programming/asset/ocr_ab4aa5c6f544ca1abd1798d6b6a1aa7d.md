+   1. If \( f(n) = \mathcal{O}(n^{\log_b a - \epsilon}) \) for some constant \( \epsilon > 0 \), then:
+   
+   \( T(n) \in \Theta(n^{\log_b a}). \)

+   2. If \( f(n) = \Theta(n^{\log_b a} (\log n)^k) \), with \( k \ge 0 \), then:
+   
+   \( T(n) \in \Theta(n^{\log_b a} (\log n)^{k+1}). \)

+   3. If \( f(n) = \Omega(n^{\log_b a + \epsilon}) \) with \( \epsilon > 0 \), and \( f(n) \) satisfies the regularity condition (\( af(n/b) \le df(n) \) for some constant \( d < 1 \), and for all \( n \) sufficiently large), then:
+   
+   \( T(n) \in \Theta(f(n)). \)

For example, for

\( T(n) = \begin{cases} 1 & \text{if } n = 1, \\ T(n/2) + 2^n & \text{if } n > 1, \end{cases} \)

it is possible to find an \( \epsilon > 0 \) such that the order of \( f(n) = 2^n \) will be greater than that of \( n^{\log_2 1 + \epsilon} = n^\epsilon \). Indeed, in this example any value \( \epsilon > 0 \) would be valid since the exponential order of \( 2^n \) is always greater than the order of a polynomial. Thus, this recurrence relation falls in the third case of the master theorem, which implies that \( T(n) \in \Theta(2^n) \).

When \( f(n) \) is a polynomial of degree \( k \) we can apply the following simpler version of the master theorem:

\( T(n) \in \begin{cases} \Theta(n^k) & \text{if } \frac{a}{b^k} < 1 \\ \Theta(n^k \log n) & \text{if } \frac{a}{b^k} = 1 \\ \Theta(n^{\log_b a}) & \text{if } \frac{a}{b^k} > 1 \end{cases} \) (3.28)

This result can be derived through the expansion method. Consider the following recurrence relation:

\( T(n) = \begin{cases} c & \text{if } n = 1, \\ aT(n/b) + dn^k & \text{if } n > 1, \end{cases} \) (3.29)