This implies that:

\(f(n) = n^2 + 3n + 2 \le n^2 + n^2 \le 2n^2 = 2g(n)\) for all \(n \ge 4\).

Let \(c = 2\) and \(n_0 = 4\). Then, \(f(n) \le cg(n)\) for all \(n \ge 4\). It now follows that \(f(n) = O(g(n)) = O(n^2)\).

In general, we can prove the following theorem. We state the theorem without proof.

**Theorem:** Let \(f(n)\) be a nonnegative real-valued function such that:

\(f(n) = a_m n^m + a_{m-1} n^{m-1} + \dots + a_1 n + a_0\),

in which \(a_i\)’s are real numbers, \(a_m \neq 0, n \ge 0\), and \(m\) is a nonnegative integer. Then:

\(f(n) = O(n^m)\).

In Example 18-8, we use the preceding theorem to establish the Big-O of certain functions.

# EXAMPLE 18-8

In the following, \(f(n)\) is a nonnegative real-valued function.

| Function | Big-O |
| :--- | :--- |
| \(f(n) = an + b\), in which \(a\) and \(b\) are real numbers and \(a\) is nonzero | \(f(n) = O(n)\) |
| \(f(n) = n^2 + 5n + 1\) | \(f(n) = O(n^2)\) |
| \(f(n) = 4n^6 + 3n^3 + 1\) | \(f(n) = O(n^6)\) |
| \(f(n) = 10n^7 + 23\) | \(f(n) = O(n^7)\) |
| \(f(n) = 6n^{15}\) | \(f(n) = O(n^{15})\) |

# EXAMPLE 18-9

Suppose that \(f(n) = 2\log_2 n + a\), in which \(a\) is a real number. It can be shown that \(f(n) = O(\log_2 n)\).