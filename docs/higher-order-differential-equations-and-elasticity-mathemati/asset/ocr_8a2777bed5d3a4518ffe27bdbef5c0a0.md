# 5.8.1 Differential Equation with Factorizable Operator

If an \(N\)-th order differential equation cannot be reduced to first or second or some lower order, it may still be possible to decompose its solution into equations of lower order. The factorizable linear differential equation of order \(N+M\), involving (standard CXVII) the successive application of two differential operators or orders N, M:

\(\left\{ P_N \left( \frac{d}{dx} \right) \left\{ Q_M \left( \frac{d}{dx} \right) \right\} \right\} y(x) = B(x), \quad (5.187)\)

may be decomposed into the solution of an \(N\)-th order equation (5.188a):

\(\left\{ P_N \left( \frac{d}{dx} \right) \right\} w(x) = B(x), \quad \left\{ Q_M \left( \frac{d}{dx} \right) \right\} y(x) = w(x), \quad (5.188a, b)\)

followed by the solution of an \(M\)-th order equation (5.188b). As an example, we consider the linear second-order differential equation (5.189a):

\(1 = \left\{ \left( x \left( \frac{d}{dx} - 1 \right) \right) \left( \frac{d}{dx} - 1 \right) \right\} y(x) = xy'' - (1+x)y' + y, \quad (5.189a, b)\)

that can be decomposed in two linear first-order differential equations with homogeneous (5.190a) (constant (5.190b] coefficients:

\(xw' = w + 1, \quad y' - y = w. \quad (5.190a, b)\)

The linear second-order differential equation (5.189b) obtained (5.189a) by composition of (5.190a, b) has neither constant nor homogeneous coefficients. The former is a linear equation with homogeneous coefficients (5.190a), whose solution (3.20, 3.31a, b) is (5.191):

\(w = x \left\{ C_1 + \int \frac{dx}{x^2} \right\} = C_1 x - 1; \quad (5.191)\)

substituting (5.191) into (5.190b) leads to another linear equation, with constant coefficients (5.192a):

\(y' = y + C_1 x - 1, \quad y = C_2 e^x - C_1 x + 1 - C_1, \quad (5.192a, b)\)

whose solution (5.192b) is the general integral of (5.189).