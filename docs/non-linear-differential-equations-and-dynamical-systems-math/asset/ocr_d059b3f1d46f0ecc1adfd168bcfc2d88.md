imaginary principal lines (subsections 4.1.8–4.1.9) and the subcritical damping (no damping) leads to the sub-case VII (of Figure 4.1(f,g)), an asymptotic point (center). The three cases (i, ii, iii) have respectively 1 + 4 + 2 = 7 sub-cases that correspond to the superposition of damped/undamped/amplified monotonic/oscillatory motions in orthogonal/oblique directions. The sub-case VI can be extended to two orthogonal oscillators with the same frequency, distinct amplitudes, and an arbitrary phase shift (subsection 4.2.7), leading to a trajectory that is an ellipse oblique to the coordinate axis (subsection 4.2.8).

# 4.2.1 Coupled Linear First-Order System

The system of two coupled first-order ordinary differential equations with constant coefficients (4.4b) ≡ (4.35b, c):

```
\(\dot{z} \equiv \frac{dz}{dt}: \quad \dot{x} = ax + by, \quad \dot{y} = cx + dy, \quad (4.35a-c)\)
```

where dot denotes derivative with regard to time (4.35a) may be considered by two methods: (i) elimination of time leading to the non-linear homogeneous first-order differential equation (4.5b) specifying the paths (section 4.1); and (ii) direct solution for the trajectory (section 4.2) implying that it is equivalent to a single second-order linear differential equation with constant coefficients obtained by elimination between (4.35b, c):

```
\(\ddot{x} = a\dot{x} + b\dot{y} = a\dot{x} + b(cx + dy) = a\dot{x} + bcx + d(\dot{x} - ax). \quad (4.36)\)
```

Thus the system of two first-order equations (4.35b, c) is of order two, since it is equivalent to a single differential equation of order two:

```
\(\left\{ P_2\left(\frac{d}{dt}\right) \right\} x, y(t) = \left\{ \frac{d^2}{dt^2} - (a+d)\frac{d}{dt} + (ad-bc) \right\} x, y(t) = 0, \quad (4.37a, b)\)
```

which is the same for the two variables; it is sufficient to solve (4.37a) for \(x\) [or (4.37b) for \(y\)], since the other variable \(y(t)\) is determined by substitution in (4.35b) [(4.35c)]. An alternative way to obtain the result (4.37a, b) is to seek solutions for \((x, y)\) as identical exponentials of time (4.38a) with distinct amplitudes:

```
\(\{x(t), y(t)\} = e^{\vartheta t} \{A, B\}: \quad \begin{bmatrix} \vartheta - a & -b \\ -c & \vartheta - d \end{bmatrix} \begin{bmatrix} A \\ B \end{bmatrix} = 0; \quad (4.38a, b)\)
```