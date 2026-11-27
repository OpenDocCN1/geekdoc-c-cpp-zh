
![](img/6111abe16905abce988c6281cdf49178_601_0.png)

![](img/6111abe16905abce988c6281cdf49178_601_1.png)

![](img/6111abe16905abce988c6281cdf49178_601_2.png)

FIGURE 21.10 Simple Derivative block-based model: (a) a Linear Function block generating a linear signal, (b) the linear function f(t) and its derivative f'(t), (c) a Signal Generator block generating a sinusoidal function, and

![](img/6111abe16905abce988c6281cdf49178_602_0.png)

FIGURE 21.10 (continued) (d) the sinusoidal function f(t) and its derivative f'(t).

And both the function f(t) and its derivative f'(t) are shown in Figure 21.10b. The Signal Generator block is used to generate a function f(t) = Asin(ωt + φ), where A = 1, ω = 2, φ = 0, and t ∈ [0, 0.2π], and its derivative f'(t) = ωAcos(ωt + φ) is evaluated numerically by the Derivative block, as shown in Figure 21.10d.

## 21.7 INTEGRATOR BLOCK DATA OPERATION

The OperateOnData() function of the CIntegratorBlock performs numerical integration of the incoming signal y' = f(t, y) to yield the numerical state vector y. In the discussion that follows, the index n is used to denote the nth iteration.

### 21.7.1 INTEGRATION

Mathematical models of real-world systems are often written in the form of first-order ordinary differential equations (ODEs) through the use of order reduction by variable substitution. For example, consider Newton's second law of motion concerning a body of mass m acted upon by a spring-damper-actuator force, resulting in the equation

```
F = k(x - x0) + cẋ + fa(x, ẋ, t)
= mẍ
(21.14)
```

- F is the total force
- k is the spring stiffness
- c is the damping coefficient
- fa(x, ẋ, t) is the actuator force
- x0 is the undeformed length of the spring
- x is the body position
- ẋ is the velocity
- ẍ is the acceleration
- t is the independent time variable

To reduce the second-order linear ODE (21.14) to a system of first-order equations, a variable substitution is made by defining a state vector

```
$$ y = \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} = \begin{bmatrix} x \\ \dot{x} \end{bmatrix} $$ (21.15)
```

and then upon differentiation, the following first-order state equations may be written

```
$$ \dot{y} = \begin{bmatrix} \dot{y}_1 \\ \dot{y}_2 \end{bmatrix} = \begin{bmatrix} \dot{x} \\ \ddot{x} \end{bmatrix} = \begin{bmatrix} F/m \end{bmatrix} = \begin{bmatrix} m^{-1}(k(y_1 - y_{1,0}) + c y_2 + f_a(y_1, y_2, t)) \end{bmatrix} $$ (21.16)
```

where y_{1,0} = x_0. That is, the first-order ODE

```
$$ \dot{y} = f(t, y) $$ (21.17)
```

results.

An analytic solution may not be readily available for the state space equations (21.17), and hence numerical methods must be used to compute a suitable solution, i.e., the state vector y representing the system being modeled. The following derivation of Euler's method used for numerical integration follows closely the work of Shabana [2].

The state space equations

```
$$ \dot{y}(t) = \frac{dy}{dt} = f(t, y) $$ (21.18)
```

with the initial condition, y(t = t0) = y0, may be integrated to obtain

```
$$ \int_{y_0}^{y_1} dy = \int_{t_0}^{t_1} f(t, y) dt $$ (21.19)
```

```
$$ \Rightarrow y_1 - y_0 = \int_{t_0}^{t_1} f(t, y) dt $$ (21.20)
```

where the integral with respect to time may be approximated as

```
$$ \int_{t_0}^{t_1} f(t, y) dt \approx h f(t_0, y_0) $$ (21.21)
```

where the time-step size h = t1 - t0 = \Delta t, and upon substitution into (21.20), one obtains

```
$$ y_1 = y_0 + h f(t_0, y_0) $$ (21.22)
```

This procedure may be repeated for consecutive values of \( t_n, n = 0, 1, 2, ... \) to arrive at the general expression of Euler's method for the \( m \)th iteration

```
\( y_{n+1} = y_n + hf(t_n, y_n) \)
```

where the state vector \( y_n = y(t = t_n) \).

### 21.7.2 TRUNCATION ERROR AND METHOD ORDER

The following discussion indicates the relationship between the truncation error and the order of a numerical method and follows closely the work of Fisher [3] and Fox et al. [4]. For the remainder of this section, let \( y(t_{n+1}) \) be the exact solution and \( y_{n+1} \) be its approximation through the use of a numerical method.

A recurrence relation is a numerical method that determines \( y_{n+1} \) from \( k \) previous values \( y_n, y_{n-1}, ..., y_{n-k+1} \). If \( k = 1 \), then the method is a single-step method, and if \( k > 1 \), then it is a multistep method. Euler's method (21.23) determines \( y_{n+1} \) from only \( y_n \) (and of course \( t_n, h \), and the definition of the derivative \( y' = f(t_n, y_n) \)), and hence it is a single-step method.

The local truncation error \( d_n \) for a vector system, or \( d_n \) for a scalar equation, is defined as the error made in one step of a numerical method, if the previous values were exact, and there were no roundoff error, i.e.,

```
\( d_n = y(t_{n+1}) - y_{n+1} \)
```

which is the difference between the actual and computed values of the function at \( t_{n+1} \). The second term on the right-hand side of (21.24) is in fact

```
\( y_{n+1} = y(t_n) + hf(t_n, y(t_n)) \)
```

since the previous value \( y(t_n) \) is assumed to be exact. Hence, for Euler's method,

```
\( d_n = y(t_{n+1}) - y_{n+1} \)
\( = y(t_{n+1}) - y(t_n) - hf(t_n, y(t_n)) \)
```

Now, if a Taylor series expansion of \( y \) is performed about \( t_n \), given the existence of \( \ddot{y}, \dddot{y}, \partial f/\partial y \) and \( \partial f/\partial t \) on \( (t_n, t_{n+1}) \), then

```
\( y(t_{n+1}) = y(t_n) + hy'(t_n) + O(h^2) \)
\( = y(t_n) + hf(t_n, y(t_n)) + O(h^2) \)
```

and substituting this in (21.26) yields

```
\( d_n = O(h^2) \)
```

as \( h \to 0 \).

The global truncation error \( e_n \) for a vector system, or \( e_n \) for a scalar equation, at \( t_n \), is the difference between the actual \( y(t_n) \) and computed \( y_n \) solutions disregarding roundoff error, i.e.,

```
\( e_n = y(t_n) - y_n \)
```

The accuracy of a numerical method is usually discussed in terms of its order that is expressed using the local truncation error \( d_n \), if

```
\( d_n = O(h^{p+1}) \) (21.30)
```

as \( h \to 0 \), then the numerical method is of order \( p \). On comparison of (21.28) and (21.30), one will notice that Euler's method is of first order (\( p = 1 \)).

### 21.7.3 HIGHER-ORDER METHODS

For real-world systems involving highly oscillatory dynamics modeled by, e.g., spring and damper forces, Shabana [2] indicates that the higher-order derivative terms involve higher powers of the system frequency, e.g., \(\omega\), and as \(\omega\) increases, the error increases, since the error expression for Euler's method involves derivatives of second order and above, i.e., \(y'' = f'(t, y)\). Hence, more accurate numerical integration schemes are used in practice, e.g., the fourth-order Runge-Kutta single-step scheme and the multistep predictor-corrector Adams' methods, where an explicit formula is used to predict the solution at \( t_{n+1} \), and this predicted solution is substituted into a corrector formula to determine the corrected solution. This approach is used to control the size of the truncation error [2].

The single-step fourth-order Runge-Kutta method involves summation of terms evaluated using the current time \( t_n \) and vector \( y_n \) as follows:

```
\( y_{n+1} = y_n + \frac{h}{6}(k_1 + 2k_2 + 2k_3 + k_4) \) (21.31)
```

where

```
\( k_1 = f(t_n, y_n) \)

\( k_2 = f\left(t_n + \frac{1}{2}h, y_n + \frac{1}{2}hk_1\right) \)

\( k_3 = f\left(t_n + \frac{1}{2}h, y_n + \frac{1}{2}hk_2\right) \)

\( k_4 = f(t_n + h, y_n + hk_3) \)
```

This method is only of fourth order if the fifth derivatives of \( y \) exist on the time interval in question, if not, then the method will be of lower order [4]. Clear examples of the first-order single-step Euler's scheme and the fourth-order single-step Runge-Kutta scheme may be found in Ref. [2].

### 21.7.4 IMPLEMENTING AN INTEGRATION FUNCTION

For the DiagramEng project, Euler's method is initially implemented to perform preliminary integration of models involving direct signal propagation. Consider the simple model shown in Figure 21.11, involving a Linear Function, Integrator, and an Output block. The function output
