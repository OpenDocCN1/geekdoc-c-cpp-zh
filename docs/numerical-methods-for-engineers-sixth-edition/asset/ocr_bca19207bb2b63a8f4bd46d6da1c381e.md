# PT8.1 MOTIVATION

Given a function u that depends on both x and y, the partial derivative of u with respect to x at an arbitrary point (x, y) is defined as

\(\frac{\partial u}{\partial x} = \lim_{\Delta x \to 0} \frac{u(x + \Delta x, y) - u(x, y)}{\Delta x}\) (PT8.1)

Similarly, the partial derivative with respect to y is defined as

\(\frac{\partial u}{\partial y} = \lim_{\Delta y \to 0} \frac{u(x, y + \Delta y) - u(x, y)}{\Delta y}\) (PT8.2)

An equation involving partial derivatives of an unknown function of two or more independent variables is called a partial differential equation, or PDE. For example,

\(\frac{\partial^2 u}{\partial x^2} + 2xy \frac{\partial^2 u}{\partial y^2} + u = 1\) (PT8.3)

\(\frac{\partial^3 u}{\partial x^2 \partial y} + \frac{\partial^2 u}{\partial y^2} + 8u = 5y\) (PT8.4)

\(\left( \frac{\partial^2 u}{\partial x^2} \right)^3 + 6 \frac{\partial^2 u}{\partial y^2} = x\) (PT8.5)

\(\frac{\partial^2 u}{\partial x^2} + xu \frac{\partial u}{\partial y} = x\) (PT8.6)

The order of a PDE is that of the highest-order partial derivative appearing in the equation. For example, Eqs. (PT8.3) and (PT8.4) are second- and third-order, respectively.

A partial differential equation is said to be linear if it is linear in the unknown function and all its derivatives, with coefficients depending only on the independent variables. For example, Eqs. (PT8.3) and (PT8.4) are linear, whereas Eqs. (PT8.5) and (PT8.6) are not.

Because of their widespread application in engineering, our treatment of PDEs will focus on linear, second-order equations. For two independent variables, such equations can be expressed in the following general form:

\(A \frac{\partial^2 u}{\partial x^2} + B \frac{\partial^2 u}{\partial x \partial y} + C \frac{\partial^2 u}{\partial y^2} + D = 0\) (PT8.7)

where A, B, and C are functions of x and y and D is a function of x, y, u, \(\partial u / \partial x\), and \(\partial u / \partial y\). Depending on the values of the coefficients of the second-derivative terms—A, B, C—