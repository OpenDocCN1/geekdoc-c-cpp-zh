the system near the equilibrium fixed point \(\lambda^c\) of the system of difference equations, \(\lambda^{(n+1)} = \Gamma(\lambda^{(n)})\). The \(m \times m\) Jacobian matrix of \(\Gamma(\lambda)\) has elements

\(\frac{\partial}{\partial \lambda_j} \Gamma_i(\Lambda) = \begin{cases} -1 + (1/2)(\nu_i/\mu_i)^{1/2}, & i=j \\ 0, & i \neq j \end{cases}\)

At equilibrium, equation (4.69) holds and hence the Jacobian matrix is given by

\(J = \begin{pmatrix} 0 & -\eta_1 & \cdots & -\eta_1 \\ -\eta_2 & 0 & \cdots & -\eta_2 \\ \vdots & \vdots & \ddots & \vdots \\ -\eta_m & -\eta_m & \cdots & 0 \end{pmatrix},\)

where \(\eta_i := 1 - (1/2)(\nu_i/\nu) \in (\frac{1}{2}, 1), i \in M\).

Defining a vector of perturbations, \(y^{(n)} := \lambda^{(n)} - \lambda^c\), from the equilibrium point provides a linearized fixed-point equation, \(y = Jy\). This matrix equation can be rewritten as the equivalent linear system of equations, \(By = 0\), where \(B := I - J\). It will be convenient to consider also the equivalent transformed system, \(\overline{B}y = 0\), where

\(\overline{B} := \Delta^{-1} B = \begin{pmatrix} \eta_1^{-1} & 1 & \cdots & 1 \\ 1 & \eta_2^{-1} & \cdots & 1 \\ \vdots & \vdots & \ddots & \vdots \\ 1 & 1 & \cdots & \eta_m^{-1} \end{pmatrix},\)

with \(\Delta := \text{diag}(\eta_1, \dots, \eta_m)\). Clearly, \(\overline{B}\) is symmetric and positive definite.

This linearized system will govern the behavior of the perturbation \(y\) when it is small, and so determine the behavior of the original nonlinear system within a local neighborhood of the equilibrium. The behavior of the relaxed sequential algorithm in a local neighborhood of the equilibrium can therefore be approximated in terms of our linearized system of perturbations by

\(y^{(n+1)} = (1-\omega)y^{(n)} + \omega[J^l y^{(n+1)} + J^u y^{(n)}]\)
\(= \omega J^l y^{(n+1)} + [(1-\omega)I + \omega J^u]y^{(n)},\)

where \(J^l\) and \(J^u\) are respectively the lower and upper triangle matrices of \(J\). This approximating algorithm corresponds to the Gauss-Seidel matrix-iteration procedure, \(y^{(n+1)} = G_\omega y^{(n)}\) for solving a linear system of equations (cf., e.g., Varga [194]). Here the Gauss-Seidel matrix is given by

\(G_\omega = (I - \omega J^l)^{-1} [(1-\omega)I + \omega J^u],\)

and arises from the splitting of the system matrix, \(B = I - J\), given by

\(B = M_\omega - N_\omega,\)

with nonsingular \(M_\omega := \frac{1}{\omega}I - J^l\) and \(N_\omega := \frac{1-\omega}{\omega}I + J^u\).