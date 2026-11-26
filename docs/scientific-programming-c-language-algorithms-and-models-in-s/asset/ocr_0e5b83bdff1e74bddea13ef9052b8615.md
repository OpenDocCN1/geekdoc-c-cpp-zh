the ground level ($h=0$). Vary $\theta_0$ and verify that the maximum reachable distance is $R_{max} = v_0^2/g$ for $\theta_0 = \pi/4$. In case the soccer player stands on a tower of height $h=100$ m, what is the maximum reachable distance $R_{max}$? At which angle $\theta_0$ is this distance reached? Determine numerically these values and compare the optimal trajectory with the one of the case in which $h=0$. Next, include the action of the frictional force and, for simplicity, consider $h=0$. For two values of the friction, $A=0.1$ and $A=1$, determine the maximum reachable distance $R_{max}$ and the corresponding angle $\theta_0$. Plot the trajectories of the ball in these cases and compare them to those obtained in the case without any friction.

# ## 10.7 The pendulum and chaos

Our simple pendulum may lead us far away. Here, we briefly mention the problem of chaos in dynamical systems [Gutzwiller (1990)], which can be studied in a simple context thanks to the pendulum.

We can define and study the chaos in a physical system in many ways. Probably the most intuitive (qualitative) definition is based on the fact that in a chaotic system two instances of the system, starting from very similar initial conditions or with very similar parameter values, rapidly separate. The system is no longer periodic, and it is practically impossible to predict its future position (given the fact that a tiny error, or a minor rounding, quickly and drastically changes the system trajectory). Let us try to treat this problem in a quantitative way.

We consider a pendulum under a friction force, also in presence of a periodic external force:

```
\(\ddot{\alpha}(t) = -\omega^2 \sin(\alpha(t)) - \gamma \dot{\alpha}(t) + f_0 \cos(\bar{\omega}t) \, , \quad (10.10)\)
```

where $\omega$ is the simple pendulum natural frequency (in absence of any friction or external force), $\gamma$ is the friction coefficient, $f_0$ is the external force amplitude and $\bar{\omega}$ is the frequency of the external periodic force.

# ### Hands on 10.8 - Many copies for chaos

![](bbox=[0.1, 0.85, 0.2, 0.9])

To simplify the parameter space when studying the forced pendulum with friction we can choose specific values for some constants, and vary some others. We can for example fix $\gamma = \frac{1}{2}, \omega = 1, \bar{\omega} = \frac{2}{3}, \alpha(t=0) = \frac{\pi}{2} \text{ and } \dot{\alpha}(t=0) = 0$,