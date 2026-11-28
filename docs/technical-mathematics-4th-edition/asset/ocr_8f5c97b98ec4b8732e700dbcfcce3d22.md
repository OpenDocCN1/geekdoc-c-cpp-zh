Always remember that we can never reach \(-\frac{7}{2}\) exactly, no matter how many terms in the series we add; but, by definition, \(-\frac{7}{2}\) is the sum of this series.

**EXAMPLE 20.29**
Show that each of the following series is divergent:
(a) \(1 + \frac{4}{3} + \frac{16}{9} + \cdots ; (b) \sum_{k=1}^{\infty} (-1)^k\)

**SOLUTIONS**
(a) Since \(r = \frac{4}{3}\), we can see that \(r > 1\) and so this series is divergent.
(b) The expanded series is \(-1 + 1 - 1 + 1 - 1 + 1 - 1 + \cdots\) which has partial sums
\(S_1 = -1, S_2 = 0, S_3 = -1, S_4 = 0, S_5 = -1, \dots\)
These partial sums do not get arbitrarily large, but they also do not approach some specific limit. Since \(r = -1\), we see that \(|r| = |-1| = 1\), and so this series diverges.

**EXAMPLE 20.30**
Find the fraction that has the repeating decimal form 0.232323 ....

**SOLUTION** This decimal can be thought of as the series \(0.23 + 0.0023 + 0.000023 + \cdots\), which is the geometric series \(\sum_{n=0}^{\infty} 0.23(0.01)^n\). In this series \(a_1 = 0.23\) and \(r = 0.01\), so
\(S = \frac{a_1}{1-r} = \frac{0.23}{1-0.01} = \frac{0.23}{0.99} = \frac{23}{99}\)
Thus, the decimal 0.232323 ... is equivalent to the fraction \(\frac{23}{99}\).

**EXAMPLE 20.31**
Express 4.2315315315 ... as a rational number.

**SOLUTION** The number 4.2315315315 ... repeats the digits 315. We can write the number as \(4.2 + (0.0315 + 0.0000315 + 0.0000000315 + \cdots)\). The portion inside the parentheses is an infinite geometric series with \(a_1 = 0.0315\) and \(r = 0.001\). So, \(4.2315315 \dots = 4.2 + S\), where
\(S = \frac{0.0315}{1-0.001} = \frac{0.0315}{0.999} = \frac{315}{9,990} = \frac{35}{1,110}\)
Since \(4.2 = \frac{42}{10}\), we have
\(4.2315315 \dots = \frac{42}{10} + \frac{35}{1,110} = \frac{4,662 + 35}{1,110} = \frac{4,697}{1,110}\).