# GUIDELINES FOR FINDING \( f^{-1} \)

+   1. Solve the function \( y = f(x) \) for \( x \). Let \( x = f^{-1}(y) \).
+   2. Exchange \( x \) and \( y \) to get \( y = f^{-1}(x) \).
+   3. Check the domains and ranges: The domain of \( f \) and the range of \( f^{-1} \) should be the same, as should the domain of \( f^{-1} \) and the range of \( f \).

# EXAMPLE 4.30

Find the inverse function for each of the functions: (a) \( f(x) = 4x - 5 \), (b) \( g(x) = x^3 + 5 \), and (c) \( h(x) = x^2 \).

# SOLUTIONS

(a) Let \( y = f(x) = 4x - 5 \). Solving for \( x \), we get \( x = \frac{y+5}{4} \) and we write \( f^{-1}(y) = \frac{y+5}{4} \). Since, by tradition, we usually let \( x \) represent the independent variable, we normally rewrite this as \( f^{-1}(x) = \frac{x+5}{4} \).

(b) Let \( y = g(x) = x^3 + 5 \). Then \( x = \sqrt[3]{y-5} \) and \( g^{-1}(y) = \sqrt[3]{y-5} \), or, more traditionally, \( g^{-1}(x) = \sqrt[3]{x-5} \).

(c) Let \( y = h(x) = x^2 \). Then \( x = \pm \sqrt{y} \), but this is not the inverse function of \( h(x) \). Why? Because the domain of \( h \) is all real numbers and the range of \( x = \sqrt{y} \) is the nonnegative real numbers.

The range of an inverse function is the domain of the original function. Another way of saying this is that an inverse function “undoes” what the function did. In symbols, we would write \( f^{-1}(f(x)) = x \). One way to see if you have the inverse of a function is to test some values in this equation.

To see what this means, let’s look at the first function in Example 4.30: \( f(x) = 4x - 5 \). We said that \( f^{-1}(x) = \frac{x+5}{4} \). If we try the value \( x = 2 \) in \( f(x) = 4x - 5 \), we get \( f(2) = 4(2) - 5 = 3 \). Now evaluate

\( f^{-1}(3) = \frac{3+5}{4} \)
\( = \frac{8}{4} \)
\( = 2 \)

Good! We started and ended with 2, or \( f^{-1}(f(2)) = f^{-1}(3) = 2 \).