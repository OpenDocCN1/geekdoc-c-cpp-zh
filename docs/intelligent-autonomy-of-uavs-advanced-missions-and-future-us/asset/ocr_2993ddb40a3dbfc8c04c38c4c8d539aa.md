+   1. Gain: the thrust gain is computed via a function $M : \mathbb{R}^2 \rightarrow \mathbb{R}$, an increasing function as the distance from the center of the camera plane increases:

$M(\tilde{x}_{t,i}(k)) = m_i(k) = 1 - \exp \left( - \frac{1}{2} \tilde{x}_{t,i}(k) \Sigma_m^{-1} \tilde{x}_{t,i}(k) \right)$ (5.20)

$\Sigma_m^{-1}$ being the covariance matrix.

+   2. Direction: the thrust direction is computed by projecting $\tilde{x}_{t,i}(k)$ on two virtual axes on the camera plane, used as a reference to infer the target dynamics.

$a_{x,i}(k) = sgn(\tilde{x}_{t,i}(k).e_{x,i}) m_i(k) \\ a_{y,i}(k) = sgn(\tilde{x}_{t,i}(k).e_{y,i}) m_i(k)$ (5.21)

where $sgn()$ is the sign function, $. $ is the scalar product, $e_{x,i} = \mathbf{R}_{c,i}e_1$, $e_{y,i} = \mathbf{R}_{c,i}e_2$ with $\mathbf{R}_{c,i}$ is the fixed orientation of the camera with respect to $\mathbf{R}_i(k)$, $e_1, e_2$ being the unitary vectors in the body-fixed plane.

In [46], the proposed vision-based servoing can deal with noisy and missing target observations, accounting for UAV oscillations. The flight direction of each camera is inferred via geometric derivation, and the formation is maintained by employing a distributed algorithm that uses the target position information on the camera plane and the position of neighboring flying cameras.

# Moving uncooperative target tracking in wind

The UAV's motion on the horizontal plane in the presence of wind can be described by the following equations:

$\dot{x}_a = v_a \cos \psi_a + v_w \cos \psi_w \\ \dot{y}_a = v_a \sin \psi_a + v_w \sin \psi_w \\ \dot{\psi}_a = \omega_a \\ \dot{\psi}_w = \omega_a$ (5.22)

where $(x_a, y_a), v_a, \psi_a$ respectively, the UAV's inertial position, airspeed and heading angle, $u_a, \omega_a$ are the acceleration and turning rate control inputs, $v_w, \psi_w$ represent the speed and direction of the wind. The relative motion between a fixed-wing UAV and a ground moving target can be described as:

$\dot{\ell} = v_a \sin \tilde{\psi}_r - v_t \sin \tilde{\psi}_t + v_w \sin \tilde{\psi}_w$ (5.23) \\ $\dot{\lambda} = \frac{-v_a \cos \tilde{\psi}_r + v_t \cos \tilde{\psi}_t - v_w \cos \tilde{\psi}_w}{\ell + R}$ (5.24)

where $\tilde{\psi}_r = \psi_s - \lambda, R$ is a positive constant denoting the desired separation distance, $v_t$ is the target velocity, $\ell$ denotes the distance error; $\lambda = \theta - \frac{\pi}{2}$ with