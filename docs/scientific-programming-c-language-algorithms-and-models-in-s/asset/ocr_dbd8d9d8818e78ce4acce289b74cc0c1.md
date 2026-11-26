lem of the simple pendulum, depicted in a diagrammatic way in Figure 10.2, is interesting since it behaves as a harmonic oscillator in the limit of small oscillations. Unlike for the harmonic oscillator here we do not have a simple analytic solution. It is a nonlinear systems, for which the numerical computation plays a very important role.

We consider a pendulum of fixed length L (the rod of the pendulum can be considered to be rigid), and the angle \(\alpha(t)\) specifies the pendulum's position at time t: we are dealing with a one-dimensional problem. The linear velocity and the acceleration, both measured along the arc (\(\alpha\) is measured in radiants) are given by the expressions

```
\begin{cases} v(t) = L \frac{d\alpha(t)}{dt} = L \dot{\alpha}(t), \\ a(t) = L \ddot{\alpha}(t). \end{cases}
```

We are describing a physical situation in which the friction can be neglected. The forces we need to take into account are the gravity force, \(mg\), pointing downwards, and the constraining force given by the rigid rod that holds the pendulum's mass. This implies we need to consider the component of the gravity force acting tangentially on the point of the arc along which the mass is moving. The motion equations are given by

```
m \ L \ \ddot{\alpha}(t) = -m \ g \ \sin(\alpha(t))
```

or also

```
\ddot{\alpha}(t) = -\frac{g}{L} \ \sin(\alpha(t))
```

This is a nonlinear equation, more complex than the one of the harmonic oscillator. Let us immediately point out though, that in the limit of small oscillations, i.e., for small \(\alpha(t)\), we obtain that

```
\sin(\alpha(t)) \simeq \alpha(t)
```

and, therefore,

```
\ddot{\alpha}(t) \simeq -\frac{g}{L} \ \alpha(t)
```

In this limit we find the equations of the harmonic oscillator. For small oscillations the motion of the simple pendulum coincides with the one of a spring attached to a mass.

The system's total energy is conserved and it is given by the sum of a kinetic energy term \(K(t)\) and a potential energy term \(V(t)\):

```
E = K + V = \frac{m \ L^2}{2} \dot{\alpha}(t)^2 + m \ g \ L \ (1 - \cos(\alpha(t)))
```