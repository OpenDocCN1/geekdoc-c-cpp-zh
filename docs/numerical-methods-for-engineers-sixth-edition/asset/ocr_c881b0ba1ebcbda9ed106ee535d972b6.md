Recall from Sec. 22.1.1 that Richardson extrapolation provided a means to obtain an improved integral estimate $I$ by the formula [Eq. (22.4)]

$I \cong I(h_2) + \frac{1}{(h_1/h_2)^2 - 1} [I(h_2) - I(h_1)]$ (23.6)

where $I(h_1)$ and $I(h_2)$ are integral estimates using two step sizes $h_1$ and $h_2$. Because of its convenience when expressed as a computer algorithm, this formula is usually written for the case when $h_2 = h_1/2$, as in

$I \cong \frac{4}{3} I(h_2) - \frac{1}{3} I(h_1)$ (23.7)

In a similar fashion, Eq. (23.7) can be written for derivatives as

$D \cong \frac{4}{3} D(h_2) - \frac{1}{3} D(h_1)$ (23.8)

For centered difference approximations with $O(h^2)$, the application of this formula will yield a new derivative estimate of $O(h^4)$.

# EXAMPLE 23.2 Richardson Extrapolation

**Problem Statement.** Using the same function as in Example 23.1, estimate the first derivative at $x = 0.5$ employing step sizes of $h_1 = 0.5$ and $h_2 = 0.25$. Then use Eq. (23.8) to compute an improved estimate with Richardson extrapolation. Recall that the true value is $-0.9125$.

**Solution.** The first-derivative estimates can be computed with centered differences as

$D(0.5) = \frac{0.2 - 1.2}{1} = -1.0 \quad \epsilon_t = -9.6\%$

and

$D(0.25) = \frac{0.6363281 - 1.1035156}{0.5} = -0.934375 \quad \epsilon_t = -2.4\%$

The improved estimate can be determined by applying Eq. (23.8) to give

$D = \frac{4}{3}(-0.934375) - \frac{1}{3}(-1) = -0.9125$

which for the present case is a perfect result.

The previous example yielded a perfect result because the function being analyzed was a fourth-order polynomial. The fitting outcome was due to the fact that Richardson extrapolation is actually equivalent to fitting a higher-order polynomial through the data and then evaluating the derivatives by centered divided differences. Thus, the present case matched the derivative of the fourth-order polynomial precisely. For most other functions, of course, this would not occur and our derivative estimate would be improved but not