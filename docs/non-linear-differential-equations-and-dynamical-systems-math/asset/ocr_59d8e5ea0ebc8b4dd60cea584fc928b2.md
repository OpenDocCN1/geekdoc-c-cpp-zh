# NOTE 3.11: Reduction of the Number of Variables of a Differential

The vector (3.313c) may be substituted in the integrability condition (3.234c) in two steps (3.315a-c):

\(\nabla \wedge \tilde{Y} = -\nabla \wedge (\tilde{v}, 0) = \begin{pmatrix} -\frac{\partial v}{\partial y} & \frac{\partial v}{\partial x} \end{pmatrix}, 0 \right\},\) (3.315a)

\(0 = \tilde{Y} \cdot (\nabla \wedge \tilde{Y}) = -\frac{\partial u}{\partial x} \frac{\partial v}{\partial y} + \frac{\partial u}{\partial y} \frac{\partial v}{\partial x} = - \begin{vmatrix} \partial u / \partial x & \partial u / \partial y \\ \partial v / \partial x & \partial v / \partial y \end{vmatrix}.\) (3.315b, c)

The first line of the determinant (3.315c) does not vanish, so the determinant can be zero only if the second line is proportional to the first:

\(\frac{\partial v}{\partial x} = \mu \frac{\partial u}{\partial x}, \frac{\partial v}{\partial y} = \mu \frac{\partial u}{\partial y},\) (3.316a, b)

implying (3.316c):

\(dv = \frac{\partial v}{\partial x} dx + \frac{\partial v}{\partial y} dy = \mu du, \mu = \frac{dv}{du},\) (3.316c, d)

that the function \(v\) depends only on \(u\) in (3.316db), and possibly on the parameter \(z\). It follows that:

\(\lambda(X dx + Y dy + Z dz) = du - v dz,\) (3.317)

where (3.312a-c) was used, is a first-order differential with two variables \(u, z\) hence it has (3.318a) an integrating factor \(\eta\):

\(dw = \eta(du - v dz) = \lambda \eta(X dx + Y dy + Z dz), w(x, y, z) = C,\) (3.318a-c)

implying that the first-order differential with three variables (3.219) has an integrating factor \(\lambda \eta\) in (3.318b) and hence its solution is (3.318c). QED.

# NOTE 3.12: Integration of a First-Order Differential with Four Variables

The preceding proof of sufficiency of the integrability conditions also provides a method (standard LXXXV) of integration of a first-order differential with \(N\) variables by reducing it to two variables in \(N - 2\) steps. This is