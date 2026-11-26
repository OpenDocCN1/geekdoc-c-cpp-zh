
performing a preliminary step with some other algorithm) and one of its velocity versions. Next, we analyze the predictor-corrector method and the second and fourth order Runge-Kutta schemes. Finally we discuss the stability of integration methods, examining the Euler and the Euler-Cromer methods in detail.

## 10.1.1 Verlet and velocity Verlet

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

The velocity v in the Verlet algorithm is obtained from equation (10.4) as a difference between two numbers ($x_{n+1}$ and $x_{n-1}$) of the same order of magnitude. This difference decreases as $\Delta t$ becomes small. This might lead to serious rounding errors, possibly invalidating the numerical integration (as discussed in detail in Section 1.4).

To avoid these problems at least partially, we can derive and use a different integration scheme, starting from the Verlet method. We add and subtract the quantity $\frac{x_{n+1}}{2}$ on the right side of equation (10.3), and we divide the terms $x_{n-1}$ and $x_n$ in two equal parts:

$$x_{n+1} = x_n + \frac{1}{2}(x_{n+1} - x_{n-1}) - \frac{1}{2}x_{n+1} - \frac{1}{2}x_{n-1} + x_n + \phi_n \Delta t^2$$

Using equation (10.4), we find that:

$$x_{n+1} = x_n + v_n \Delta t - \frac{1}{2}(x_{n+1} - 2x_n + x_{n-1}) + \phi_n \Delta t^2$$

The term between parentheses in the previous expression is a discrete approximation (up to the order we are considering) of the second derivative:

$$\ddot{x}(t) \xrightarrow{\Delta t \to 0} \frac{x_{n+1} - 2x_n + x_{n-1}}{\Delta t^2}$$

Therefore, we can write that

$$x_{n+1} = x_n + v_n \Delta t + \frac{1}{2}\phi_n \Delta t^2$$

that is the new iterative relation to compute x. This is precisely the result that we would obtain if we truncate the Taylor expansion after the second order.

We now derive the new scheme to compute $v_{n+1}$ in the new Verlet algorithm. Writing (10.4) for $v_{n+1}$ we have that

$$v_{n+1} = \frac{x_{n+2} - x_n}{2 \Delta t}$$

To eliminate $x_{n+2}$ from the previous formula we write equation (10.3) for $x_{n+2}$, i.e.,

$$x_{n+2} = 2x_{n+1} - x_n + \phi_{n+1} \Delta t^2$$

This results in the following expression for $v_{n+1}$:

$$v_{n+1} = \frac{1}{\Delta t} \left( x_{n+1} - x_n + \phi_{n+1} \frac{\Delta t^2}{2} \right)$$

Now we just need to isolate $x_n$ in equation (10.3) to obtain an expression for $v_{n+1}$ as a function of $v_n$:

$$x_n = \frac{1}{2}(x_{n+1} + x_{n-1}) - \frac{1}{2}\phi_n \Delta t^2$$

giving

$$v_{n+1} = \frac{1}{\Delta t} \left( \frac{x_{n+1} - x_{n-1}}{2} + \frac{\phi_n + \phi_{n+1}}{2} \Delta t^2 \right) = v_n + \frac{\phi_n + \phi_{n+1}}{2} \Delta t .$$

We have obtained the following two iterative equations

$$\left\{ \begin{array}{ c } x_{n+1} = x_n + v_n \Delta t + \frac{1}{2} \phi_n \Delta t^2 , \\ v_{n+1} = v_n + \frac{\phi_n + \phi_{n+1}}{2} \Delta t . \end{array} \right.$$

that define the velocity Verlet method. If in the previous equation to compute the new velocity we would have used the new force (instead of the average of the force at the previous step and of the new force), the asymptotic error of the method would have been larger. The mathematical steps we have used would been important to achieve this more accurate results, compared to, for example, Newton method.

## Hands on 10.1 - The Verlet algorithm

![](img/570d1241c963f2cc16893c13be889b10_300_0.png)

Apply the two Verlet algorithms, and compare their performance. As in Exercises 1 and 5, follow how the energy behaves with time. Verify how the energy conservation law is violated when \(\Delta t \to 0\).

As the equations defining the algorithm depend on an index n, we might think that in our numerical implementation of the problem we need to use one or more arrays. Instead, if there are no better reasons to do so, we do not need to define arrays (with a size equal to the number of simulated time steps) containing all values of the positions and the coordinates. The values at a given time step only depend on the values of the positions and the velocities at the previous step. So we just need two scalar variables for each one of these variables (or a struct, or a two-dimensional array).

## 10.1.2 Predictor-corrector and Runge-Kutta

We now define two important integration methods, but we will not analyze them in detail. The first one is the predictor-corrector method. It is of great importance because it belongs to a vast category of methods, where a first estimate of the quantities that will have to be integrated is used to build the true numerical integration step. In one version of these method, we define a prediction

$$x_{n+1}^{(p)} = x_{n-1} + 2v_n \Delta t ,$$

from which we can obtain a preliminary estimate for the predicted force \(\phi_{n+1}^{(p)}\) that is in our case a function of the position \(x\) (this is not the value we will actually find for the force \(\phi_{n+1}\) at step \(n+1\)). So, \(\phi_{n+1}^{(p)}\) is computed using the value \(x_{n+1}^{(p)}\) which will not be the value of the coordinate at time \(n+1\). Instead, using \(\phi_{n+1}^{(p)}\) we compute \(v_{n+1}\) and we define \(x_{n+1}\) as:

\(\begin{aligned} v_{n+1} &= v_n + \frac{\phi_{n+1}^{(p)} + \phi_n}{2} \Delta t, \\ x_{n+1} &= x_n + \frac{v_{n+1} + v_n}{2} \Delta t. \end{aligned}\)

The method is not self-starting. A first step needs to be made, for example with the Euler method. The predictor-corrector method can be generalized to higher orders. The idea behind all these methods is to first “predict” a value and then correct it. Remember Figures 9.2 and 9.3: we are trying to get the most out of our knowledge on the function’s behavior in the interval \(\Delta t\).

Last, but certainly not least, we mention the Runge-Kutta method and we discuss its second order version. This is a very popular approach, and its results are precise enough for real simulations. The integration step consists of two parts. We write

\(x^+ = v_n \Delta t ; \quad v^+ = \phi_n \Delta t ,\)

and next we compute

\(\begin{cases} x_{n+1} = x_n + (v_n + \frac{1}{2}v^+) \Delta t , \\ v_{n+1} = v_n + \phi(x_n + \frac{1}{2}v^+, v_n + \frac{1}{2}v^+) \Delta t . \end{cases}\) (10.5)

The Runge-Kutta method can be generalized to higher orders. As far as the physical problems that we discuss in the following are concerned, it is preferable to use the Runge-Kutta algorithm (the simple second order version defined by equation (10.5) or, even better, a more accurate version).

## Hands on 10.2 - Predictor-corrector and Runge-Kutta

![](img/570d1241c963f2cc16893c13be889b10_301_0.png)

Use the predictor-corrector algorithm or the Runge-Kutta method to study the equations of motion. It could be interesting to search in one of the textbooks cited in the bibliography or on the Internet for the equations defining the Runge-Kutta method of a higher order. Try to implement it and to analyze the resulting behavior.
