# EXAMPLE 20.21

Find the first five partial sums of the series \(\sum_{k=1}^n k^2\).

# SOLUTION

\(S_1 = 1^2 = 1\)
\(S_2 = 1^2 + 2^2 = 5\)
\(S_3 = 1^2 + 2^2 + 3^2 = 14\)
\(S_4 = 1^2 + 2^2 + 3^2 + 4^2 = 30\)
\(S_5 = 1^2 + 2^2 + 3^2 + 4^2 + 5^2 = 55\)

# ARITHMETIC SERIES

Now let's look at the series formed from the two special sequences that we studied in Section 20.2. An arithmetic sequence has a first term of \(a_1\) and a common difference \(d\). The sum of the first \(n\) terms of an arithmetic sequence is the \(n\)th partial sum of the sequence:

\(S_n = a_1 + (a_1 + d) + (a_1 + 2d) + (a_1 + 3d) + \cdots + [a_1 + (n - 1)d] \quad (1)\)

If we write the \(n\)th term \(a_n\) first, then \(S_n\) could be written as

\(S_n = a_n + (a_n - d) + (a_n - 2d) + (a_n - 3d) + \cdots + [a_n - (n - 1)d] \quad (2)\)

If we add the corresponding terms of equations (1) and (2), we get

\(2S_n = (a_1 + a_n) + (a_1 + a_n) + (a_1 + a_n) + (a_1 + a_n) + \cdots + (a_1 + a_n)\)

The right-hand side has \(n\) terms that are all the same, \(a_1 + a_n\). Thus, we have the following sum \(S_n\) of the first \(n\) terms of an arithmetic sequence.

# SUM OF FIRST \(n\) TERMS OF AN ARITHMETIC SEQUENCE

The sum \(S_n\) of the first \(n\) terms of an arithmetic sequence is

\(S_n = \frac{n(a_1 + a_n)}{2}\)

where \(a_1\) is the first term and \(a_n\) is the \(n\)th term.

# EXAMPLE 20.22

Find the sum of the first eight terms of the arithmetic sequence 3, 8, 13, 18, 23, 28, 33, 38, ....

# SOLUTION

We will use the formula \(S_n = \frac{n(a_1 + a_n)}{2}\) with \(n = 8\), \(a_1 = 3\), and \(a_8 = 38\).

\(S_8 = \frac{8(3 + 38)}{2} = 164\)