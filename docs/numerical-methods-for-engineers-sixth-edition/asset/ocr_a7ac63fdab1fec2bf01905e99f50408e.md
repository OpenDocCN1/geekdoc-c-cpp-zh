Therefore, in polar coordinates (\(\alpha = d^2\theta/dt^2\)),

\(-W \sin \theta = \frac{Wl}{g} \alpha = \frac{Wl}{g} \frac{d^2\theta}{dt^2}\)

or

\(\frac{d^2\theta}{dt^2} + \frac{g}{l} \sin \theta = 0\) (28.15)

This apparently simple equation is a second-order nonlinear differential equation. In general, such equations are difficult or impossible to solve analytically. You have two choices regarding further progress. First, the differential equation might be reduced to a form that can be solved analytically (recall Sec. PT7.1.1), or second, a numerical approximation technique can be used to solve the differential equation directly. We will examine both of these alternatives in this example.

Solution. Proceeding with the first approach, we note that the series expansion for \(\sin \theta\) is given by

\(\sin \theta = \theta - \frac{\theta^3}{3!} + \frac{\theta^5}{5!} - \frac{\theta^7}{7!} + \cdots\) (28.16)

For small angular displacements, \(\sin \theta\) is approximately equal to \(\theta\) when expressed in radians. Therefore, for small displacements, Eq. (28.15) becomes

\(\frac{d^2\theta}{dt^2} + \frac{g}{l} \theta = 0\) (28.17)

which is a second-order linear differential equation. This approximation is very important because Eq. (28.17) is easy to solve analytically. The solution, based on the theory of differential equations, is given by

\(\theta(t) = \theta_0 \cos \sqrt{\frac{g}{l}} t\) (28.18)

where \(\theta_0 =\) the displacement at \(t = 0\) and where it is assumed that the velocity (\(v = d\theta/dt\)) is zero at \(t = 0\). The time required for the pendulum to complete one cycle of oscillation is called the period and is given by

\(T = 2\pi \sqrt{\frac{l}{g}}\) (28.19)

Figure 28.17 shows a plot of the displacement \(\theta\) and velocity \(d\theta/dt\) as a function of time, as calculated from Eq. (28.18) with \(\theta_0 = \pi/4\) and \(l = 2\) ft. The period, as calculated from Eq. (28.19), is 1.5659 s.

The above calculations essentially are a complete solution of the motion of the pendulum. However, you must also consider the accuracy of the results because of the assumptions