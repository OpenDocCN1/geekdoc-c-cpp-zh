But the right side of this inequality is simply \(N^2\), which means that

\(\frac{N^2 + N}{2} \le N^2\)

for all values of \(N \ge 1\), as required by the definition.

You can use a similar argument to show that any polynomial of degree \(k\), which can be expressed in general terms as

\(a_k N^k + a_{k-1} N^{k-1} + a_{k-2} N^{k-2} + \dots + a_2 N^2 + a_1 N + a_0\)

is \(O(N^k)\). To do so, your goal is to find constants \(C\) and \(N_0\) so that

\(a_k N^k + a_{k-1} N^{k-1} + a_{k-2} N^{k-2} + \dots + a_2 N^2 + a_1 N + a_0 \le C \times N^k\)

for all values of \(N \ge N_0\).

As in the preceding example, start by letting \(N_0\) be 1. For all values of \(N \ge 1\), each successive power of \(N\) is at least as large as its predecessor, so

\(N^k \ge N^{k-1} \ge N^{k-2} \ge \dots \ge N \ge 1\)

This property in turn implies that

\(a_k N^k + a_{k-1} N^{k-1} + a_{k-2} N^{k-2} + \dots + a_1 N + a_0\)
\(\le |a_k| N^k + |a_{k-1}| N^k + |a_{k-2}| N^k + \dots + |a_1| N^k + |a_0| N^k\)

where the vertical bars surrounding the coefficients on the right side of the equation indicate absolute value. By factoring out \(N^k\), you can simplify the right side of this inequality to

\((|a_k| + |a_{k-1}| + |a_{k-2}| + \dots + |a_1| + |a_0|) N^k\)

Thus, if you define the constant \(C\) to be

\(|a_k| + |a_{k-1}| + |a_{k-2}| + \dots + |a_1| + |a_0|\)

you have established that

\(a_k N^k + a_{k-1} N^{k-1} + a_{k-2} N^{k-2} + \dots + a_2 N^2 + a_1 N + a_0 \le C \times N^k\)

This result proves that the entire polynomial is \(O(N^k)\).