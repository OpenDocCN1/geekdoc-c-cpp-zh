# 5.7.3 Differential Equation not Involving the Independent Variable

The case of the independent variable x is missing from (5.164b), leads to an N-th order equation (5.168a) involving (standard CXIV) only N-th and (N - 1)-th derivatives:

0 = y^{(N)}(x) - h(y^{(N-1)}(x)) = w' - h(w): \quad x + C_1 = \int^w \frac{d\xi}{h(\xi)}, \quad (5.168a-c)

that reduces to a first-order differential equation (5.168b); the first integral (5.168c) solved for x in (5.162a) specifies the general integral (5.165b) of (5.168a) involving a further (N - 1) quadratures. As an example, we consider the equation (5.169a):

y''^2 = y'' = \frac{dy''}{dx}, \quad dx = \frac{dy''}{y''^2}, \quad C_1 - x = \frac{1}{y''}, \quad (5.169a-c)

that is separable (5.169b), leading to a first integral (5.169c); a further two quadratures of (5.169c) ≡ (5.170a):

y'' = -\frac{1}{x - C_1}, \quad y' = C_2 - \log(x - C_1), \quad (5.170a, b)

y = C_3 + C_2 x - (x - C_1) [\log(x - C_1) - 1], \quad (5.170c)

yield (5.170b) the general integral (5.170c) of (5.169a).

# 5.7.4 Differential Equation Involving Only Derivatives of Orders N and N - 2

In (5.168a), replacing the (N - 1)-th derivative by the (N - 2)-th derivative leads to an N-th order differential equation relating (Standard XCV) the N-th to the (N - 2)-th derivative (5.171b):

w = y^{(N-2)}(x): \quad 0 = y^{(N)}(x) - h(y^{(N-2)}(x)) = w'' - f(w), \quad (5.171a-c)

that latter reduces to a second-order equation (5.171c) for (5.171a). The solution of the latter is given by (5.149) = (5.172a):

x + C_2 = \int^w |C_1^2 + 2 \int^h(\xi) d\xi|^{-\frac{1}{2}} d\xi, \quad w = w(x; C_1, C_2), \quad (5.172a, b)