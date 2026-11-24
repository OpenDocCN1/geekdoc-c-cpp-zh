(b) Prove by elimination that there is only one solution to the equation: \(m^2 - 17n^2 = 1\), where \(m\) and \(n\) are natural numbers and, \(1 \le m \le 500, 1 \le n \le 500\).

```
# Part (a).
import numpy as np
for n in range(1, 101):
    num1 = np.sqrt(2 * n**2)
    num2 = int(np.round(np.sqrt(2 * n**2)))
    if abs(num1 - num2) < 0.01:
        print(num2, "divided by", n, "is approximately sqrt(2)")
```

```
# Part (b).
# An example of a program with for loops and if statements.
# The final value, 501, is not included in range in Python.
for m in range(1, 501):
    for n in range(1, 501):
        if m**2 - 17 * n**2 == 1:      # Note the Boolean ==.
            print("The unique solution is, m =",m, "and n =",n)
```

Solutions:
(a) Approximations to \(\sqrt{2}\) are \(\frac{99}{70}\) and \(\frac{140}{99}\), (b) The unique solution is, \(m = 33, n = 8\).

At this point, it is worth pointing out that there are mathematical research groups around the world who are attempting mathematical proof using AI. See the recent Nature article entitled “Advancing mathematics by guiding human intuition with AI” [4], for example. AI is discussed in some detail in the third section of this book.

# EXERCISES

4.1 Use Python to:

+   (a) Simplify \((2 - \sqrt{5})^4\).
+   
+   (b) Solve \(2x^2 - 3x - 2 = 0\).
+   
+   (c) Solve the simultaneous equations, \(y - x = 1, x^2 + y^2 = 2\).
+   
+   (d) Determine the equation of the line tangent to the circle \(x^2 + y^2 - 10x - 10y + 45 = 0\), at the point \(P(3, 4)\). Plot the curves on one graph.
+   
+   (e) Plot the curve \(y = 2\sin(2\pi t)\).

4.2 Use Python to:

+   (a) Factorize \(x^4 - 2x^3 - 6x^2 + 6x + 9\).
+   
+   (b) Plot \(y = \cos(x)\) and \(y = 1 - 2\cos(x - \pi)\) on the same graph.