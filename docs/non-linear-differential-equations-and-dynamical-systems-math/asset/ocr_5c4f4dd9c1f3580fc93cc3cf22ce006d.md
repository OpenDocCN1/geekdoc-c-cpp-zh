The general integral of the differential equation (4.522a) is (4.523a), and the initial conditions (4.523b, c) lead to (4.523d):

$y(x) = A \cos x + B \sin x: \quad 1 = y(0) = A, \quad 0 = y'(0) = B, \quad y(x) = \cos x.$ (4.523a-d)

The finite difference equation (4.522b) will be solved next (note 4.10) to compare with the exact solution (4.523d).

# NOTE 4.10: General Solution of a Finite Difference Equation

The finite difference equation (4.522b) has (subsection 1.9.1) solution of the form (1.444a) $\equiv$ (4.524a) where $\lambda$ is a root of the characteristic polynomial (4.524b):

$y_n = \lambda^n: \quad 0 = \lambda^2 - 2\lambda + (1+h^2) = (\lambda - \lambda_+)(\lambda - \lambda_-).$ (4.524a-c)

The roots (4.524c) of the characteristic polynomial (4.524b) are (4.525a) leading to the general solution (4.525b) $\equiv$ (4.525c):

$\lambda_{\pm} = 1 \pm ih: \quad y_n = A(\lambda_+)^n + B(\lambda_-)^n = A(1+ih)^n + B(1-ih)^n,$ (4.525a-c)

where $A, B$ are arbitrary constants determined from initial conditions. The initial conditions (4.523b, c) for the differential equation (4.523a) correspond (4.511) to (4.526a, b) for the finite difference equation, and (4.526c, d):

$1 = y(0) = y_0, \quad 0 = y'(0) = \frac{y_1 - y_0}{h} : \quad y_1 = y_0 = 1.$ (4.526a-d)

Substituting (4.525c) in (4.526c, d) leads to (4.527a, b) implying (4.527c), which determines the two constants of integration (4.528d, e):

$1 = y_0 = A + B, \quad 1 = y_1 = A + B + ih(A - B) : \quad ih(A - B) = 0. \quad A = B = \frac{1}{2}.$ (4.527a-e)

Substitution of (4.527d, e) in (4.525b) specifies the solution of the finite difference equation (4.522b) with initial conditions (4.526c, d):

$y_n = \frac{1}{2} \left[ (1+ih)^n + (1-ih)^n \right].$ (4.528)