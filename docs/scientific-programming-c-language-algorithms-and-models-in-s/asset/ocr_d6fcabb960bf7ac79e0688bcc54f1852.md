Of course, if we know the antiderivative \( F(x) \) of \( f(x) \), we can always write a function returning its value and compute the definite integral as a difference
\( I = F(b) - F(a) \).

Unfortunately, the antiderivative of the integrand is not always known analytically. This is the case, for example, for numerous, frequently used probability distributions, from the Gaussian distribution to the \( \chi^2 \) and the Student's \( t \)-distribution. In other cases it might be necessary to create a generic integrating function, independent of the particular form of the function \( f \), to include it, e.g., in a mathematical library. In these cases, the integral \( I \) can only be approximated to its true value. This is referred to as numerical integration.

Before we show the methods for numerical integration, we observe that due to the additive property of integrals, setting \( c_0 = a, c_M = b \), we can write

\( I = \int_a^b f(x) \, dx = \sum_{i=0}^{M-1} \int_{c_i}^{c_{i+1}} f(x) \, dx = \sum_{i=0}^{M-1} I_i \),

with \( c_k \in [a, b] \forall k \). Therefore, we can limit ourselves to select one single term of the summation by choosing an interval which can be, within the limits of the computer architecture, as small as we want.

In these cases, the most natural operation is to substitute the integrand with another function. The latter should approximate the integrand well and be a function of which we know the antiderivative. Such a function exists, namely the Lagrange polynomial. Computing the integral \( I \) thus is equivalent to the evaluation of the integral of a polynomial.

\( I_i = \int_{c_i}^{c_{i+1}} f(x) \, dx \simeq I_i^{(n)} \equiv \int_{c_i}^{c_{i+1}} L_{n-1}(x) \, dx . \quad (8.17) \)

The expression (8.17) represents an entire family of different integration methods, depending on the degree of the Lagrange polynomial. The remainder of the Lagrange polynomial, given by equation (8.15), allows us to evaluate the maximum error, or, remainder, we make using such an approximation. For simplicity, we suppose all intervals composing \( [a, b] \) have the same size \( h = c_{i+1} - c_i \). Let us set

\( \delta_i^{(n)} = \left| I_i - I_i^{(n)} \right| \le \int_{c_i}^{c_{i+1}} |\Delta_n| \, dx . \)