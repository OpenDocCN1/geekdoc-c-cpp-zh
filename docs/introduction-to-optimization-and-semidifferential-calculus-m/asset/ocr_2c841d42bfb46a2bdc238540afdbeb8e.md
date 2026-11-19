# Example 9.4.

For \( f(x) = \|x\|^p/p, 1 < p < \infty \),

```
\( f^*(x^*) = \frac{1}{q}\|x^*\|^q, \frac{1}{q} + \frac{1}{p} = 1, \text{ and } f^{**}(x) = \frac{1}{p}\|x\|^p = f(x). \)
```

For the exponential function \( f(x) = \beta e^{f x}, \beta > 0, f > 0 \),

```
\( f^* (x^*) = \begin{cases} \frac{x^*}{f} \left( \ln \frac{x^*}{\beta f} - 1 \right), & \text{if } x^* > 0 \\ 0, & \text{if } x^* = 0 \\ +\infty, & \text{if } x^* < 0. \end{cases} \)
```

# Example 9.5.

For \( f(x) = \|x-a\|, a \in \mathbb{R}^n \),

```
\( f^*(x^*) = x^* \cdot a + I_{\overline{B}(0)}(x^*). \quad (9.21) \)
```

Consider the estimate

```
\( x^* \cdot x - \|x-a\| = x^* \cdot a + x^* \cdot (x-a) - \|x-a\| \le x^* \cdot a + (\|x^*\| - 1)\|x-a\|. \)
```

If \( \|x^*\| \le 1 \), then the supremum over \( x \) achieved in \( x=a \) is 0; if \( \|x^*\| > 1 \), then the supremum over \( x \) is \( +\infty \). This yields the above expression.

# Example 9.6 (Exercise 10.12).

Given two proper functions for the infimum \( f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \), their infimal convolution\(^{19}\) is defined as

```
\( (f \square g)(x) \stackrel{\text{def}}{=} \inf_{y \in \mathbb{R}^n} [f(x-y) + g(y)] \quad (9.22) \)
```

and its Fenchel-Legendre transform is given by

```
\( (f \square g)^* = f^* + g^*. \quad (9.23) \)
```

If, in addition, \( f \) and \( g \) are convex, then \( f \square g \) is convex. For \( f(x) = \|x\|_{\mathbb{R}^n} \) and \( g = I_U \), the indicator function of a nonempty set \( U \subset \mathbb{R}^n \), \( f \square g = d_U \), the distance function to \( U \). Thus, if \( U \) is convex, then \( I_U \) and \( d_U \) are convex.

# Example 9.7 (Exercise 10.13).

(i) Let \( B : \mathbb{R}^n \to \mathbb{R}^m \) be a linear map, \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \), and define the marginal value function

```
\( (Bf)(y) \stackrel{\text{def}}{=} \begin{cases} \inf_{x \in \mathbb{R}^n} \{f(x) : Bx = y\}, & \text{if } y \in \text{Im } B \\ +\infty, & \text{if } y \notin \text{Im } B. \end{cases} \quad (9.24) \)
```

Its Fenchel-Legendre transform is \( (Bf)^* = f^* \circ B^\top \) and, if \( f \) is convex, then \( Bf \) is convex.