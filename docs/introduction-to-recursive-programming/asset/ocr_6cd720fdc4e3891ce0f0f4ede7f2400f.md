If it is possible to prove both steps, then, by induction, it follows that the statement holds for all \( n \ge n_0 \). The statement would be true for \( n_0 \), and then for \( n_0 + 1 \), \( n_0 + 2 \), and so on, by applying the induction step repeatedly.

Again, consider the sum of the first \( n \) positive numbers (see (1.4)). We will try to show if the following identity (which is the induction hypothesis) involving a quadratic polynomial holds:

\( S(n) = \sum_{i=1}^n i = \frac{n(n+1)}{2} \). (1.12)

The base case is trivially true, since \( S(1) = 1(2)/2 = 1 \). For the induction step we need to show whether

\( S(n+1) = \sum_{i=1}^{n+1} i = \frac{(n+1)(n+2)}{2} \) (1.13)

holds, by assuming that (1.12) is true. Firstly, \( S(n+1) \) can be expressed as:

\( S(n+1) = \sum_{i=1}^n i + (n+1) \).

Furthermore, assuming (1.12) holds we can substitute the summation by the polynomial:

\( S(n+1) \stackrel{\text{induction hypothesis}}{=} \frac{n(n+1)}{2} + n + 1 = \frac{n^2 + n + 2n + 2}{2} = \frac{(n+1)(n+2)}{2} \),

showing that (1.13) is true, which completes the proof.

# 1.4.2 Recursive leap of faith

Recursive functions typically call themselves in order to solve smaller subproblems. It is reasonable for beginner programmers to doubt if a recursive function will really work as they code, and to question whether it is legitimate to call the function being written within its body, since it has not even been finished! However, not only can functions call themselves (in programming languages that support recursion), it is crucial to assume that they work correctly for subproblems of smaller size. This assumption, which plays a similar role as the induction hypothesis in proofs by induction, is referred to as the recursive "leap of faith." It is one of the cornerstones of recursive thinking, but also one of the hardest