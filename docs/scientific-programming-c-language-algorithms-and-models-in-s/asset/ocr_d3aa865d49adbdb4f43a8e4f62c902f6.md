We have considered the Runge-Kutta method applied to a single differential equation. It is then straightforward to extend it to the case of a couple of differential equations. To solve the first order differential equation

```
\(\dot{y}(t) = f(y(t), t)\)
```

we set

```
\(\left\{\begin{array}{ c }
y_1 = f(y_n, t_n) \Delta t \, , \\
y_2 = f\left(y_n + \frac{1}{2}y_1, t_n + \frac{1}{2}\Delta t\right) \Delta t \, , \\
y_3 = f\left(y_n + \frac{1}{2}y_2, t_n + \frac{1}{2}\Delta t\right) \Delta t \, , \\
y_4 = f\left(y_n + y_3, t_n + \Delta t\right) \Delta t \, ,
\end{array}\right.\)
(10.6)
```

and

```
\(y_{n+1} = y_n + \frac{1}{6}\left(y_1 + 2y_2 + 2y_3 + y_4\right) + \mathcal{O}\left((\Delta t)^5\right) \, .\)
(10.7)
```

The method defined by the equations (10.6) and (10.7) is easy to implement and it is robust.

# ## 10.1.3 Stability analysis

In Section 9.2.1 we discussed in very simple terms the problem of the stability of a numerical integration algorithm. We analyzed the Euler method applied to a single first order differential equation. We computed the value of a coefficient that gives information about the procedure's stability.

We now discuss how this computation is generalized in case of a system of two first-order differential equations (i.e., our laws of motion, defined by a second order differential equation which can be rewritten in terms of two first order differential equations). We analyze both the Euler and the Euler-Cromer methods, and we clarify the different nature of their behavior.

The Euler integration method for the harmonic oscillator is written as

```
\(\left\{\begin{array}{ c }
x_{n+1} = x_n + v_n \Delta t \, , \\
v_{n+1} = v_n + \phi_n \Delta t = v_n - \omega^2 x_n \Delta t \, .
\end{array}\right.\)
```

Let us write this iterative procedure in terms of a two-dimensional matrix:

```
\(\left(\begin{array}{ c }
x_{n+1} \\
v_{n+1}
\end{array}\right) = \left(\begin{array}{ c c }
1 & \Delta t \\
-\omega^2 \Delta t & 1
\end{array}\right) \left(\begin{array}{ c }
x_n \\
v_n
\end{array}\right) \equiv \mathcal{T}_E \left(\begin{array}{ c }
x_n \\
v_n
\end{array}\right) \, ,\)
```

where we have defined the transition matrix \(\mathcal{T}_E\) as

```
\(\mathcal{T}_E \equiv \left(\begin{array}{ c c }
1 & \Delta t \\
-\omega^2 \Delta t & 1
\end{array}\right) \, .\)
```