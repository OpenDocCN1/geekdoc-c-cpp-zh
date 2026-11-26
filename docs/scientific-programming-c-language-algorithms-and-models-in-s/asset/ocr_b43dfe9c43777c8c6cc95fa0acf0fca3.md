performing a preliminary step with some other algorithm) and one of its velocity versions. Next, we analyze the predictor-corrector method and the second and fourth order Runge-Kutta schemes. Finally we discuss the stability of integration methods, examining the Euler and the Euler-Cromer methods in detail.

# 10.1.1 Verlet and velocity Verlet

In Section 9.2.1 we saw that (if we substitute the infinitesimal \(dt\) with the small, but finite term \(\Delta t\)) the Taylor development up to the second order in \(dt\) leads to :

\(x_{n+1} = x_n + v_n \Delta t + \frac{1}{2} \phi_n (\Delta t)^2 + \mathcal{O}\left((\Delta t)^3\right). \quad (10.1)\)

Analogously, taking one step back in time, i.e., integrating over a time \(-\Delta t\), we find that

\(x_{n-1} = x_n - v_n \Delta t + \frac{1}{2} \phi_n (\Delta t)^2 + \mathcal{O}\left((\Delta t)^3\right). \quad (10.2)\)

By summing (10.1) and (10.2) we find that

\(x_{n+1} + x_{n-1} = 2 x_n + \phi_n (\Delta t)^2 + \mathcal{O}\left((\Delta t)^4\right),\)

where the coefficient of the cubic term in \(\Delta t\) cancels out due to parity. This last formula can be rewritten as

\(x_{n+1} = 2 x_n - x_{n-1} + \phi_n (\Delta t)^2 + \mathcal{O}\left((\Delta t)^4\right). \quad (10.3)\)

Instead, by subtracting (10.2) from (10.1) we find an estimate the velocity given by the following expression:

\(v_n = \frac{x_{n+1} - x_{n-1}}{2 \Delta t} + \mathcal{O}\left((\Delta t)^2\right). \quad (10.4)\)

Let us note that the expression for \(v_n\) is not directly used, in this case, during the integration of the motion equations. The positions and the velocities of the Verlet algorithm defined by equations (10.3) and (10.4) are, respectively, of third order and of second order.

The algorithm that we have just described is not self-starting. Indeed, given the initial conditions, at time \(t=0\), such as \(x_0\) and \(v_0\), we cannot compute \(x_2\), and therefore we cannot start the Verlet integration, since the latter needs the value of \(x_1\). We can for example use the Euler algorithm to compute \(x_1\), and systematically continue the integration with the Verlet method.