$$\Gamma = \begin{pmatrix} \sigma_{11} & \sigma_{12} & \sigma_{13} & \sigma_{14} \\ \sigma_{21} & \sigma_{22} & \sigma_{23} & \sigma_{24} \\ \sigma_{31} & \sigma_{32} & \sigma_{33} & \sigma_{34} \\ \sigma_{41} & \sigma_{42} & \sigma_{43} & \sigma_{44} \end{pmatrix} \quad \Gamma = \begin{pmatrix} A & \mathcal{Q} \\ O^T & 1 \end{pmatrix}$$ (10)

as becoming offline transformation. If $(A = R)$, i.e., a rotation matrix $(\Gamma)$, once $R^T R = I$, then :

$$\Gamma = \begin{pmatrix} R & \mathcal{Q} \\ O^T & 1 \end{pmatrix}$$ (11)

Euclidean transformation preserves parallel lines and angles, on the contrary, affine preserves parallel lines but not angles. Introducing a normalized image plane located at focal length $\phi = 1$ . For this normalized image plane, pinhole (C) is mapped into the origin of an image plane using:

$$\hat{p} = (\hat{u} \quad \hat{v})^T$$ (12)

$\hat{C}$ and P are mapped to :

$$ \hat{p} = \begin{pmatrix} \hat{u} \\ \hat{v} \\ 1 \end{pmatrix} = \frac{1}{\zeta'} (I \quad 0) \begin{pmatrix} P^c \\ 1 \end{pmatrix} $$ (13)

$$ \hat{p} = \frac{f}{\zeta'} (I \quad 0) \begin{pmatrix} \xi^w \\ \psi^w \\ \zeta^w \\ 1 \end{pmatrix} $$ (14)

we also have :

$$ \begin{pmatrix} u \\ v \\ 1 \end{pmatrix} = \frac{1}{\zeta^c} \begin{pmatrix} k\phi & 0 & u_0 \\ 0 & k\phi & v_0 \\ 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} \xi^c \\ \psi^c \\ \zeta^c \end{pmatrix} $$

$$ \begin{pmatrix} u \\ v \\ 1 \end{pmatrix} = \left( \frac{1}{\zeta^c} \right) \begin{pmatrix} k\phi & 0 & u_0 \\ 0 & k\phi & v_0 \\ 0 & 0 & 1 \end{pmatrix} (I \quad 0) \begin{pmatrix} \xi^w \\ \psi^w \\ \zeta^w \\ 1 \end{pmatrix} $$ (15)

Now once $\kappa = k\phi$ and $\beta = l\phi$, then we identify these parameters $\kappa, \beta, u_0, v_0$, as intrinsic camera parameters. In fact, they do present an inner camera imaging parameters. In matrix notation, this can be expressed as :