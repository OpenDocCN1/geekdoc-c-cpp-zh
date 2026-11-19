# Exercise 10.9.

Let A be a symmetric \( n \times n \) positive definite matrix and \( b \) a vector in \( \mathbb{R}^n \). Prove that the function
\( f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x, \quad x \in \mathbb{R}^n \)
is strongly convex on \( \mathbb{R}^n \).

# Exercise 10.10.

Find and justify the Fenchel–Legendre transforms of the following functions: (i) \( f(x) = a \cdot x + b \),
\( f^*(x^*) = \begin{cases} -b, & \text{if } x^* = a \ +\infty, & \text{if } x^* \neq a \end{cases} \quad \text{and} \quad f^{**}(x) = a \cdot x + b = f(x); \)
and (ii) \( f(x) = \|x\| \),
\( f^*(x^*) = \begin{cases} 0, & \text{if } \|x^*\| \le 1 \ +\infty, & \text{if } \|x^*\| > 1 \end{cases} \quad \text{and} \quad f^{**}(x) = \|x\| = f(x). \)

# Exercise 10.11.

Consider the function
\( f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x, \)
where \( A \) is an \( n \times n \) symmetric matrix and \( b \in \mathbb{R}^n \). Find and justify the Fenchel–Legendre transform when \( A \) is (i) positive definite and (ii) positive semidefinite.

# Exercise 10.12.

The infimum convolution of two functions \( f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) is defined as
\( (f \square g) \stackrel{\text{def}}{=} \inf_{y \in \mathbb{R}^n} [f(x - y) + g(y)]. \tag{10.1} \)

+   (i) Find the Fenchel–Legendre transform of \( f \square g \).

+   (ii) Prove that \( f \square g \) is convex if \( f \) and \( g \) are convex.

+   (iii) Compute \( f \square g \) for \( f(x) = \|x\|_{\mathbb{R}^n} \) and \( g = I_U \), the indicator function of the nonempty set \( U \subset \mathbb{R}^n \).

# Exercise 10.13.

+   (i) Let \( B : \mathbb{R}^m \to \mathbb{R}^n \) be a linear map and \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \), and define the *marginal value function*
+   \( (Bf)(y) \stackrel{\text{def}}{=} \begin{cases} \inf_{x \in \mathbb{R}^n} \{ f(x) : Bx = y \}, & \text{if } y \in \text{Im } B \ +\infty, & \text{if } y \notin \text{Im } B. \end{cases} \tag{10.2} \)

Show that \( (Bf)^* = f^* \circ B^T \) and that, if \( f \) is convex, then \( Bf \) and \( (Bf)^* \) are convex.