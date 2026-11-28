One way that we can determine the sum of an infinite series is with our earlier definition of partial sum. Remember, each partial sum \(S_n\), is the sum of the first \(n\) term in the series. This means that each partial sum is the sum of a finite number of terms. So,

+   \(S_1 = a_1\)
+   \(S_2 = a_1 + a_2\)
+   \(S_3 = a_1 + a_2 + a_3\)
+   \(\vdots\)
+   \(S_n = a_1 + a_2 + a_3 + \cdots + a_n\)

\(S_n\) is called the \(n\)th partial sum of the series \(\sum_{k=1}^{\infty} a_k\). The sequence of partial sums is \(S_1, S_2, S_3, \dots, S_n\). If it happens that, as \(n\) gets larger and larger, \(S_n\) seems to be approaching some number that we will call \(S\), we then say that \(S\) is the sum of the infinite series.

The idea of the number \(S\) is much the same as when we studied asymptotes. If you remember, a curve kept getting closer and closer to an asymptote, but never reached it. In the same way, as \(n\) gets larger, \(S_n\) will get closer and closer to \(S\), but never reach it. We say that \(S\) is the **limit** of the sequence \(S_n\) and write it symbolically as

\(S = \lim_{n \to \infty} S_n = \sum_{n=1}^{\infty} a_n\)

The symbol \(\lim_{n \to \infty} S_n\) is read “the limit of \(S_n\) as \(n\) goes to infinity.” Limits are studied in detail in calculus.

Now, let's consider a couple of infinite geometric sequences. The first one we will consider is

\(1 + \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \cdots + \frac{1}{2^{n-1}} + \cdots\)

The partial sums are

+   \(S_1 = 1\)
+   \(S_2 = 1 + \frac{1}{2} = \frac{3}{2}\)
+   \(S_3 = 1 + \frac{1}{2} + \frac{1}{4} = \frac{7}{4}\)
+   \(S_4 = 1 + \frac{1}{2} + \frac{1}{4} + \frac{1}{8} = \frac{15}{8}\)
+   \(S_5 = 1 + \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \frac{1}{16} = \frac{31}{16}\)

From Section 20.3 we know that

\(S_n = a_1 \left( \frac{1-r^n}{1-r} \right) = 1 \left[ \frac{1 - (\frac{1}{2})^n}{1 - \frac{1}{2}} \right] = 2 \left[ 1 - \left( \frac{1}{2} \right)^n \right]\)

The sequence of partial sums

\(1, \frac{3}{2}, \frac{7}{4}, \frac{15}{8}, \frac{31}{16}, \dots, 2 \left[ 1 - \left( \frac{1}{2} \right)^n \right], \dots\)

seems to be approaching 2 as a limit. Since \((\frac{1}{2})^n\) keeps getting closer and closer to 0 as \(n\) gets larger, it seems that