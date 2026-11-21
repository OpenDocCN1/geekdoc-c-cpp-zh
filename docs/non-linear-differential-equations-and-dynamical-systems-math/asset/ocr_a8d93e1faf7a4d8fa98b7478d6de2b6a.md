substituting (3.205b, c) in (3.176b) leads to (3.205d); it follows that if (standard LXXII) the inexact (3.177c) differential (3.177a, b) has coefficients satisfying (3.206a):

\frac{x^2 \Omega}{Xx + Yy} = \frac{x^2}{Xx + Yy} (\frac{\partial Y}{\partial x} - \frac{\partial X}{\partial y}) = k(\frac{y}{x}); \quad \lambda(\frac{y}{x}) = \exp \{ \int^{y/x} k(v) dv \}, (3.206a, b)

there is an integrating factor (3.174) depending only on the ratio of variables (3.206b). As an example, the differential (3.207a) with coefficients (3.207b, c) is inexact (3.207d):

0 = (2x + y) dx + (2y - x) dy: \quad \{X, Y\} = \{2x + y, 2y - x\}, \quad \Omega = -2; (3.207a-d)

the condition (3.206a) is satisfied (3.208a):

\frac{\Omega x^2}{Xx + Yy} = -\frac{x^2}{x^2 + y^2} = -\frac{1}{1 + y^2/x^2} = k(\frac{y}{x}), (3.208a)

\lambda(\frac{y}{x}) = \exp \{ - \int^{y/x} \frac{dv}{1 + v^2} \} = \exp [ - \arctan(\frac{y}{x}) ], (3.208b)

leading to the integrating factor (3.208b), whose differential is:

d\lambda = -\lambda d [ \arctan(\frac{y}{x}) ] = -\lambda \frac{d(y/x)}{1 + y^2/x^2} = \lambda \frac{y dx - x dy}{x^2 + y^2}. (3.208c)

Multiplying the inexact differential (3.207a) by the integrating factor (3.208b) leads to an exact differential:

0 = \lambda [ (2x + y) dx - (x - 2y) dy ] = \lambda (y dx - x dy) + 2\lambda (x dx + y dy) = (x^2 + y^2) d\lambda + \lambda d(x^2 + y^2) = d [ \lambda (x^2 + y^2) ], (3.209)

where (3.208c) was used. Equating the term in square brackets to an arbitrary constant in (3.209) and using (3.208b) it follows that:

x^2 + y^2 = \frac{C}{\lambda} = C \exp [ \arctan(\frac{y}{x}) ], (3.210)

is the general integral (3.210) of the inexact differential (3.207a).