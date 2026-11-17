# 5.4 Equations Solvable for the Variables or Slope

Among the singular differential equations (sections 5.1–5.2) of first-order (chapter 3), the Clairaut equation (subsections 5.3.1–5.3.2) is generalized by the D’Alembert equation (subsections 5.3.3–5.3.4). The solution of a special differential equation that has special integrals often involves (sections 5.3–5.4) differentiation of the differential equation with regard to the independent or dependent variable. A further generalization is the first-order differential equations solvable for the dependent (independent) variable, that may also have singular integrals [subsections 5.4.2 (5.4.3)]. Besides the first-order differential equations solvable for the dependent or independent variable (subsections 5.4.1–5.4.3), a third case is solvability for the slope (subsection 5.4.4); an example of the latter is the first-order differential equation (section 5.4) on the slope.

# 5.4.1 Equation Solvable for the Dependent or Independent Variable

A further generalization of the D’Alembert’s equation (5.38a–c), is (Standard CI) a first-order differential equation (5.1b), solvable for the independent variable (5.45b) involving a differentiable function (5.45a):

$h \in \wp(|R^2): \quad y = h(x, p); \quad p = \frac{dy}{dx} = \frac{\partial h}{\partial x} + \frac{\partial h}{\partial p} \frac{dp}{dx}, \quad (5.45a-c)$

differentiation of (5.45b) with regard to x yields (5.45c); the latter (5.45c) is a differential equation no longer involving y, that is it is of the form (5.46a):

$\frac{dp}{dx} = \frac{p - \partial h / \partial x}{\partial h / \partial p} \equiv H(x, p); \quad x = x(p; C), \quad (5.46a, b)$

whose solution is (5.46b), where C is an arbitrary constant of integration. Eliminating p between (5.45b; 5.46b) specifies the general integral in the implicit form, (5.1c).

If, instead, the first-order differential equation (5.1b) is (standard CII) solvable for x in (5.47b) and involves a differentiable function (5.47a):

$g \in \wp(|R^2): \quad x = g(y, p), \quad \frac{1}{p} = \frac{dx}{dy} = \frac{\partial g}{\partial y} + \frac{\partial g}{\partial p} \frac{dp}{dy}, \quad (5.47a-c)$

differentiation with regard to y in (5.47c) leads to (5.48a):

$\frac{dp}{dy} = \frac{1/p - \partial g / \partial y}{\partial g / \partial p} \equiv G(y, p), \quad y = y(p; C), \quad (5.48a, b)$