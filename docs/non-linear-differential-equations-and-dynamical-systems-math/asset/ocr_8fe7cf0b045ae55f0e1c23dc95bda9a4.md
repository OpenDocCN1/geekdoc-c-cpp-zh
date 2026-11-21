# ## 3.9.1 Exact Differential in Three Variables

The differential with two variables (3.145b) has a vector of coefficients with two components (3.145a), implying that: (i) in order to be an exact differential specified by a single function (section 3.8) an integrability condition must be met; and (ii) for an inexact differential (section 3.9) an integrating factor always exists because it supplies a second function. As the number of variable increases there are more vector components to be satisfied and hence more constraints on (i) exact differentials and (ii) integrating factors. For example, the first-order differential in three variables (3.219):

$$0 = X(x, y, z)dx + Y(x, y, z)dy + Z(x, y, z)dz, \quad (3.219)$$

is exact if it coincides with the differential of a function of three variables (3.220a), implying that three conditions must be met (3.220b):

$$d\Phi = X dx + Y dy + Z dz: \quad \{X, Y, Z\} = \left\{ \frac{\partial \Phi}{\partial x}, \frac{\partial \Phi}{\partial y}, \frac{\partial \Phi}{\partial z} \right\}. \quad (3.220a, b)$$

If the integral function has continuous second-order derivatives (3.221a), the cross second-order derivatives are equal (3.221b-d):

$$\Phi \in C^2(\left[R^3\right]): \quad \frac{\partial^2 \Phi}{\partial y \partial x} = \frac{\partial^2 \Phi}{\partial x \partial y}, \quad \frac{\partial^2 \Phi}{\partial z \partial x} = \frac{\partial^2 \Phi}{\partial x \partial z}, \quad \frac{\partial^2 \Phi}{\partial y \partial z} = \frac{\partial^2 \Phi}{\partial z \partial y}. \quad (3.221a-d)$$

This implies that the vector of coefficients has continuous first-order derivatives (3.222a) and hence follows (3.222b-d):

$$X, Y, Z \in C^1(\left[R^3\right]): \quad \frac{\partial X}{\partial y} = \frac{\partial Y}{\partial x}, \frac{\partial X}{\partial z} = \frac{\partial Z}{\partial x}, \frac{\partial Y}{\partial z} = \frac{\partial Z}{\partial y}. \quad (3.222a-d)$$

The curl of a three-dimensional vector (3.222a) is given in Cartesian coordinates by (III.6.41a) = (3.223a, b):

$$\vec{\Omega} = \nabla \wedge \vec{X} = \begin{vmatrix} \hat{e}_x & \hat{e}_y & \hat{e}_z \\ \frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \\ X & Y & Z \end{vmatrix} = \hat{e}_x \left( \frac{\partial Z}{\partial y} - \frac{\partial Y}{\partial z} \right) + \hat{e}_y \left( \frac{\partial X}{\partial z} - \frac{\partial Z}{\partial x} \right) + \hat{e}_z \left( \frac{\partial Y}{\partial x} - \frac{\partial X}{\partial y} \right), \quad (3.223a, b)$$