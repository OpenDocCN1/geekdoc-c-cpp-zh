
- d) dissipate certain quantities.

The last two aspects will be discussed in more detail when we study Hamiltonian problems.

To conclude the presentation of Euler schemes, we will now return to the practical implementation of the implicit method. We have seen that when \(y_n\) is known, each new iteration is constructed as the solution of the nonlinear problem

\(z = y_n + \Delta t f(t_n + \Delta t, z).\)

We introduce the following function, which is parameterized by \(t_n, y_n,\) and \(\Delta t\):

\(\Psi : z \in \mathbb{R}^D \longmapsto z - y_n - \Delta t f(t_n + \Delta t, z).\)

We therefore seek a process that would allow us to calculate (an approximation to) the root of the function \(\Psi\). The construction relies on an iterative process – Newton's method – whose main idea is as follows. If \(z_*\) satisfies \(\Psi(z_*) = 0\), Taylor's formula leads to

\(\Psi(z_*) = 0 = \Psi(z) + \nabla \Psi(z)(z_* - z) + \|z_* - z\|\epsilon(z_* - z) \text{ with } \lim_{|h| \to 0} \epsilon(h) = 0.\)

The idea involves considering only the leading part in the right-hand term, which is therefore a linear function of \(z_*\), in order to define a sequence, and we will attempt to show that it indeed approaches \(z_*\). More specifically, we take a vector \(z^{(0)}\) and then define the following iterative scheme:

- a) Constructing the matrix

\(M^{(k)} = \begin{pmatrix} \partial_{z_1} \Psi_1(z^{(k)}) & \partial_{z_2} \Psi_1(z^{(k)}) & \dots & \partial_{z_D} \Psi_1(z^{(k)}) \\ \partial_{z_1} \Psi_2(z^{(k)}) & \partial_{z_2} \Psi_2(z^{(k)}) & \dots & \partial_{z_D} \Psi_2(z^{(k)}) \\ \vdots & \vdots & & \vdots \\ \partial_{z_1} \Psi_D(z^{(k)}) & \partial_{z_2} \Psi_D(z^{(k)}) & \dots & \partial_{z_D} \Psi_D(z^{(k)}) \end{pmatrix},\)

(It is the Jacobian matrix of \(\Psi\) evaluated at \(z^{(k)}\).)

- b) Solving the linear system \(M^{(k)}\zeta^{(k)} = \Psi(z^{(k)}),\)

- c) Letting \(z^{(k+1)} = z^{(k)} - \zeta^{(k)}.\)

In other words, since $M^{(k)} = \nabla\Psi(z^{(k)})$, $z^{(k+1)}$ satisfies

$$\Psi(z^{(k)}) + \nabla\Psi(z^{(k)}) \cdot (z^{(k+1)} - z^{(k)}) = 0$$

(or $z^{(k+1)} = z^{(k)} - [\nabla\Psi(z^{(k)})]^{-1}\Psi(z^{(k)})$. However, in practice, it is preferable to solve one linear system rather than calculating the inverse of a matrix. The efficiency of this algorithm is confirmed by the following statement.

### THEOREM 1.12 (Convergence of Newton's Method)

Let $\Psi : \mathbb{R}^D \to \mathbb{R}^D$ be a $C^2$ function and $z_* \in \mathbb{R}^D$, such that $\Psi(z_*) = 0$. Suppose that the matrix $\nabla\Psi(z_*) \in \mathcal{M}_D(\mathbb{R})$ is invertible. There exists a $\epsilon > 0$, such that if $|z^{(0)} - z_*| \le \epsilon$, then for every $k \in \mathbb{N}$, we have $|z^{(k)} - z_*| \le \epsilon$ and the sequence $(z^{(k)})_{k \in \mathbb{N}}$ converges towards $z_*$.

We will see that convergence of $z^{(k)}$ towards $z_*$ is fast: we will effectively establish that there exists a $\kappa > 0$, such that

$$|z^{(k+1)} - z_*| \le \kappa |z^{(k)} - z_*|^2.$$ [1.16]

We say the convergence is _quadratic_. Indeed, we can write $r^{(k)} = \kappa |z^{(k)} - z_*|$, which satisfies $r^{(k+1)} \le (r^{(k)})^2$. An immediate recurrence leads to the estimate

$$r^{(k)} \le (r^{(0)})^{2^k}$$

which proves that $\lim_{k \to \infty} |z^{(k)} - z_*| = \lim_{k \to \infty} \frac{r^{(k)}}{\kappa} = 0$, given that $r^{(0)} \le \kappa \epsilon < 1$.

However, the success of the method depends on the fact that the initial iteration is “close enough” to the desired point $z_*$. In practice, we do not know $z_*$ or $\kappa$ (and therefore $\epsilon$). It may be that the algorithm does not converge and that it does not allow for a correct determination of $z_*$. In that case, we must find another way to approach $z_*$, even if somewhat approximately, but sufficiently well to return to Newton’s method. Finally, as we will see in the proof, the assumption that $\nabla\Psi(z_*)$ is invertible is crucial. Figure 1.1 shows a convergence defect for the method. The function $\Psi$ that we studied is equal to $\pi x^2/2$ in the neighborhood of the origin: it cancels itself out at that point, which is also a minimum of the function. Other than in a “small” neighborhood of 0, the function $\Psi$ is linear, with a rather small slope. Moreover, the function is constructed in such a way as to gather that behavior regularly. As can be seen in the figure, when Newton’s method starts from a point that is not close enough to the origin, it oscillates between two values.

### PROOF OF THEOREM 1.12

The first stage consists of ensuring that the matrix $\nabla\Psi(z)$ remains invertible when $z$ is in a sufficiently small neighborhood of $z_*$. We can write

$$\nabla\Psi(z) = \nabla\Psi(z_*) - (\nabla\Psi(z_*) - \nabla\Psi(z)) = \nabla\Psi(z_*) (I - M(z))$$

$$\text{with } M(z) = [\nabla\Psi(z_*)]^{-1} (\nabla\Psi(z_*) - \nabla\Psi(z)).$$

![](img/37e215dcb7e89ca3a6f4fef860ad1174_61_0.png)

Figure 1.1. Illustration of non-convergence for Newton's method. The algorithm starts from a point marked as x and oscillates between two values indicated by a •

However, recall that if \( H \in \mathcal{M}_D(\mathbb{R}) \) satisfies \(\|H\| < 1\), then \((I - H)\) is invertible. The series \(\sum_{k=0}^{\infty} H^k\) is normally convergent and \((I - H)^{-1} = \sum_{k=0}^{\infty} H^k\). Therefore, \(\nabla \Psi(z)\) is invertible whenever the matrix \(M(z)\) has a norm strictly smaller than 1, as a product of invertible matrices. For \(z = z_*\), we have \(M(z) = 0\) and \(z \mapsto \nabla \Psi(z)\) is continuous. It follows that there exists an \(\epsilon_1 > 0\), such that for every \(|z - z_*| < \epsilon_1\), we have \(\|M(z)\| < 1\) and therefore \(\nabla \Psi(z)\) is invertible. Moreover, for \(|z - z_*| \le \epsilon_1\), we have

\(\|\nabla \Psi(z)\|^{-1} = \|(I - M(z))^{-1} \nabla \Psi(z_*)\|^{-1} \le \|(I - M(z))^{-1}\| \|\nabla \Psi(z_*)\|^{-1} \le \|\nabla \Psi(z_*)\|^{-1} \sum_{k=0}^{\infty} \|M(z)\|^k = \frac{\|\nabla \Psi(z_*)\|^{-1}}{1 - \|M(z)\|}.\)

Next, we write \(\kappa_1 > 0\), such that for all \(|z - z_*| \le \epsilon_1\), we have

\(\|[\nabla \Psi(z)]^{-1}\| \le \kappa_1.\)

Suppose that $|z^{(k)} - z_*| \le \epsilon < \epsilon_1$, for a certain $\epsilon > 0$. We define $z^{(k+1)}$ as a solution to the linear problem

\(\nabla \Psi(z^{(k)})(z^{(k+1)} - z^{(k)}) + \Psi(z^{(k)}) = 0.\)

Since \(\Psi(z_*) = 0\), we can rewrite the relation in the form of

\(\nabla \Psi(z^{(k)})(z^{(k+1)} - z_*) - \nabla \Psi(z^{(k)})(z^{(k)} - z_*) + \Psi(z^{(k)}) - \Psi(z_*) = 0.\)

We therefore have

\(\nabla \Psi(z^{(k)})(z^{(k+1)} - z_*) = \nabla \Psi(z^{(k)})(z^{(k)} - z_*)\)
\(+ \int_0^1 \frac{d}{dt} \left( \Psi(z^{(k)} + t(z_* - z^{(k)})) \right) dt\)
\(= \int_0^1 \left( \nabla \Psi(z^{(k)}) - \nabla \Psi(z^{(k)} + t(z_* - z^{(k)})) \right) (z^{(k)} - z_*) dt\)
\(= - \int_0^1 \int_0^1 t D^2 \Psi(z^{(k)} + \theta t(z_* - z^{(k)})) (z^{(k)} - z_*, z^{(k)} - z_*) d\theta dt.\)

However, $|z^{(k)} + \theta t(z_* - z^{(k)}) - z_*| = (1 - \theta t)|z^{(k)} - z_*| \le \epsilon \le \epsilon_1$ for every $0 \le \theta, t \le 1$, and since \(\Psi\) is a function of class $C^2$, there exists a $\kappa_2 > 0$, such that for all $|u - z_*| \le \epsilon_1$, and every \(\xi \in \mathbb{R}^D\), we have $|D^2\Psi(u)(\xi, \xi)| \le \kappa_2|\xi|^2$. It follows that

\(\left| \int_0^1 \int_0^1 t D^2\Psi(z^{(k)} + \theta t(z_* - z^{(k)}))(z^{(k)} - z_*, z^{(k)} - z_*) \, d\theta \, dt \right| \le \kappa_2 |z^{(k)} - z_*|^2.\)

By writing \(\kappa = \kappa_1 \kappa_2\), we deduce that

\(|z^{(k+1)} - z_*| \le \kappa |z^{(k)} - z_*|^2.\)

However, we assumed that $|z^{(k)} - z_*| \le \epsilon < \epsilon_1$, implying that $|z^{(k+1)} - z_*| \le \kappa \epsilon^2$. In order to repeat the argument, we will impose $0 < \epsilon < \min(\frac{1}{\kappa}, \epsilon_1)$ in such a way that all elements of the sequence thus defined satisfy $|z^{(k)} - z_*| \le \epsilon$. This discussion allows us to show [1.16], with $\kappa \epsilon < 1$, by construction and therefore theorem 1.12 is proved. \(\square\)

Returning to the implicit Euler method, we define $y_{n+1}$ by applying Newton's algorithm to the function \(\Psi(z) = z - y_n - \Delta t f(t_n + \Delta t, z)\), with $z^{(0)} = y_n$. In order to make \(\lim_{k \to \infty} z^{(k)}\) numerically accessible, we set a stopping criterion and stop the iterative process when the relative error \(\frac{|z^{(k+1)} - z^{(k)}|}{|z^{(k)}|}\) exceeds a previously fixed tolerance limit.
