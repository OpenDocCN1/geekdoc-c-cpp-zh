
Therefore, we have

\(\frac{d}{dt} \det(\mathscr{I}) = \text{tr}(\mathscr{I}^{-1} \nabla_X U \mathscr{I}) \det(\mathscr{I}) = \text{div}_X(U) \det(\mathscr{I}) = 0.\)

So \(t \mapsto \det(\mathscr{I}(t))\) is constant. Since for \(t=0\) we have \(\mathscr{I}(0) = \mathbb{I}\), we conclude that \(\det(\mathscr{I}(t)) = 1\).

We use the same observations to demonstrate iii). Indeed, we have

\(\frac{d}{dt} [\mathscr{I}^T \mathbb{I} \mathscr{I}] = [\nabla_X U \mathscr{I}]^T \mathbb{I} \mathscr{I} + \mathscr{I}^T \mathbb{I} [\nabla_X U \mathscr{I}] = \mathscr{I}^T [(\nabla_X U)^T \mathbb{I} + \mathbb{I} \nabla_X U] \mathscr{I} = \mathscr{I}^T [(\mathbb{I} D^2 H)^T \mathbb{I} + \mathbb{I} D^2 H] \mathscr{I} = \mathscr{I}^T [D^2 H (-\mathbb{I}) + \mathbb{I} D^2 H] \mathscr{I} = 0\)

using the fact that \(D^2 H\) is symmetric and lemma 1.11. We therefore conclude that \(\mathscr{I}(t)^T \mathbb{I} \mathscr{I}(t) = \mathscr{I}(0)^T \mathbb{I} \mathscr{I}(0) = \mathbb{I}\). We also note that this property implies ii) since it leads to \(\det(\mathbb{I}) = 1 = \det(\mathscr{I}(t)^T \mathscr{I}(t)) = \det(\mathbb{I}) [\det(\mathscr{I}(t))]^2\) and therefore \([\det(\mathscr{I}(t))]^2 = 1\). However, for \(t=0\), we have \(\det(\mathscr{I}(0)) = 1\). It follows, by continuity, that \(\det(\mathscr{I}(t)) = 1\) for all \(t \ge 0\).

The typical example of the Hamiltonian problem is given by the description of a pendulum's movement, which we will now describe.

## 1.3.1. The pendulum problem

Consider a pendulum subject to the action of its own weight. The pendulum's position is tracked by the vector \(OM(t)\) with coordinates \(\ell(\sin(\theta(t)), \cos(\theta(t)))\) in the canonical basis \((e_x, e_y)\), with \(\ell\) being the cord length. Newton's second law of motion leads to the vectorial relation

\(m \frac{d^2}{dt^2} OM(t) = m g e_y + T = \ell \begin{pmatrix} \frac{d^2 \theta(t)}{dt^2} \cos(\theta(t)) - (\frac{d\theta(t)}{dt})^2 \sin(\theta(t)) \\ -\frac{d^2 \theta(t)}{dt^2} \sin(\theta(t)) - (\frac{d\theta(t)}{dt})^2 \cos(\theta(t)) \end{pmatrix}\)

where \(g > 0\) is the acceleration of gravity, \(m\) is the pendulum's mass and \(T\) is the traction exerted by the cord, which is a force carried by the vector \(OM\).

We project this relation in the direction perpendicular to \(OM(t)\). This makes it possible to get rid of the traction force. The following formula is therefore obtained by multiplying the first component by \(\cos(\theta(t))\) and the second one by \(-\sin(\theta(t))\) and then performing the sum:

\(\frac{d^2\theta(t)}{dt^2} = -\frac{g}{\ell}\sin(\theta(t)).\)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_120_0.png)

Figure 1.18. Simple pendulum

We note that \(\frac{g}{\ell}\) is homogeneous to the square of a frequency (that is to \(1/time^2\)). We let \(\xi(t) = \frac{d\theta(t)}{dt}\) and \(\Theta(t) = (\theta(t), \xi(t))\) in such a way that this second-order equation can be rewritten like a first-order system

\(\frac{d}{dt}\Theta(t) = \begin{pmatrix} \xi(t) \\ -\frac{g}{\ell}\sin(\theta(t)) \end{pmatrix} = f(\Theta(t)).\)

This system is autonomous: the function \(f : (\theta, \xi) \in \mathbb{R}^2 \mapsto (\xi, -\frac{g}{\ell}\sin(\theta)) \in \mathbb{R}^2\) is \(C^1\) and its derivatives are uniformly bounded. Therefore, the Cauchy problem has a unique solution defined for all times. It is a Hamiltonian system associated with the function

\(H(\theta, \xi) = \frac{1}{2}[\xi^2 + \frac{g}{\ell}(1 - \cos(\theta))].\)

The quantity \(H(\theta(t), \xi(t))\) is conserved throughout time.

For small oscillations \(|\theta(t)| \ll 1\), we can approximate \(\sin(\theta(t))\) by \(\theta(t)\). We can therefore expect that the solution of [1.33] remains near the solution \(\theta_L\) of the *linear problem*

\(\frac{\mathrm{d}^2 \theta_L(t)}{\mathrm{d}t^2} = -\frac{g}{\ell} \theta_L(t).\) [1.34]

This equation can be expressed in the form of a first-order linear system

\(\frac{\mathrm{d}}{\mathrm{d}t} \begin{pmatrix} \theta_L(t) \\ \xi_L(t) \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -g/\ell & 0 \end{pmatrix} \begin{pmatrix} \theta_L(t) \\ \xi_L(t) \end{pmatrix},\)

which can be associated with the following Hamiltonian

\(H_L(\theta, \xi) = \frac{1}{2} (|\xi|^2 + \frac{g}{\ell} |\theta|^2).\)

Of course, replacing the problem [1.33] with the problem [1.34] is an approximation, which relies on the assumption of small derivations with respect to the equilibrium position \(\theta = 0\). This approximation can be verified with the following statement.

**PROPOSITION 1.6.**- Let \(\epsilon > 0\) and \(f_1, f_2\) be two functions defined on \(\mathbb{R}^+ \times \mathbb{R}^D\), uniformly \(L\)-Lipschitz in the state variable and such that \(\|f_1 - f_2\|_\infty \le \epsilon\). Consider the solutions \(x_j\) of \(\frac{\mathrm{d}}{\mathrm{d}t} x_j(t) = f_j(t, x_j(t))\), with \(x_j(0) = x_{j,\text{init}}\). Then, we have

\(|x_1(t) - x_2(t)| \le |x_{1,\text{init}} - x_{2,\text{init}}| e^{Lt} + \frac{\epsilon}{L} (e^{Lt} - 1).\)

**PROOF.**- We roughly estimate

\(|x_1(t) - x_2(t)| = \left| x_{1,\text{init}} - x_{2,\text{init}} + \int_0^t (f_1(s, x_1(s)) - f_2(s, x_2(s))) \, \mathrm{d}s \right|\)
\(\le |x_{1,\text{init}} - x_{2,\text{init}}| + \int_0^t |f_1(s, x_1(s)) - f_1(s, x_2(s))| \, \mathrm{d}s\)
\(+ \int_0^t |f_1(s, x_2(s)) - f_2(s, x_2(s))| \, \mathrm{d}s\)
\(\le |x_{1,\text{init}} - x_{2,\text{init}}| + L \int_0^t |x_1(s) - x_2(s)| \, \mathrm{d}s + \epsilon \int_0^t \, \mathrm{d}s.\)

Using Grönwall's lemma, we obtain

\(|x_1(t) - x_2(t)| \le |x_{1,\text{init}} - x_{2,\text{init}}| e^{Lt} + \epsilon \int_0^t e^{L(t-s)} \, \mathrm{d}s\)
\(= |x_{1,\text{init}} - x_{2,\text{init}}| e^{Lt} + \frac{\epsilon}{L} (e^{Lt} - 1).\)

This estimate determines how close are the solutions of differential equations whose right-hand sides are close. However, we see that this estimate is based on the fact that \(\sin(\theta)\) and \(\theta\) are close when \(\theta\) is small. Given \(\epsilon > 0\), we can find a small enough \(0 < \theta_0 < \pi/2\), such that for all \(|\theta| \le \theta_0\), we have \(|\sin(\theta) - \theta| \le \epsilon\). We assume that the pendulum is released with no initial speed. Thus, conservation of energy implies that

$$
\frac{1}{2} \left| \frac{d}{dt} \theta \right|^2 + \frac{g}{\ell}(1 - \cos(\theta)) = \frac{g}{\ell}(1 - \cos(\theta_0)), \quad \frac{1}{2} \left| \frac{d}{dt} \theta_L \right|^2 + \frac{g}{\ell} \frac{\theta_L^2}{2} = \frac{g}{\ell} \frac{\theta_0^2}{2}.
$$

It follows that \(|\theta(t)| \le \theta_0, |\theta_L(t)| \le \theta_0\). We infer that

$$
|\theta(t) - \theta_L(t)| + \left| \frac{d}{dt} \theta(t) - \frac{d}{dt} \theta_L(t) \right| \le \epsilon e^t.
$$

The solutions of [1.33] and [1.34] remain close for only short periods of time. $\square$

The solutions of [1.34] are of the form

$$
\theta_L(t) = A \cos(\omega t) + B \sin(\omega t), \quad \omega = \sqrt{\frac{g}{\ell}}
$$

where $A$ and $B$ are determined with the initial conditions

$$
A = \theta_L(0), \quad B = \frac{\frac{d}{dt} \theta_L(0)}{\omega}.
$$

In particular, the solution of [1.34] satisfies

$$
\frac{d}{dt} ((\xi_L(t))^2 + \frac{g}{\ell} (\theta_L(t))^2) = 0
$$

and the solutions describe ellipses in the phase plane \((\theta, \xi)\). We therefore do not need a numerical scheme to know the solution of [1.34]. Nevertheless, it is interesting to study the behavior of schemes, for which we have determined convergence, on this simple example, and to note that they can have different properties with respect to energy criteria.

In order to analyze the behavior of numerical schemes, it is convenient to modify the time scale, by letting

$$
s = \omega t.
$$

We thus work with a variable \( s \) with no dimension. We write \( \theta_L(s) = \theta_L(s/\omega) \) and \( \tilde{\xi}_L(s) = \frac{1}{\omega} \xi_L(s/\omega) \). We obtain

\(\frac{d}{ds} \begin{pmatrix} \tilde{\theta}_L \\ \tilde{\xi}_L \end{pmatrix} = \mathbb{J} \begin{pmatrix} \tilde{\theta}_L \\ \tilde{\xi}_L \end{pmatrix}, \quad \mathbb{J} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix},\)

that is to say (1.34) where we have replaced \( g/\ell \) with 1. With these variables, the trajectories describe circles in the phase plane \( (\dot{\theta}, \dot{\xi}) \) because conservation of energy is expressed as \( \frac{d}{ds}(|\theta_L(s)|^2) \). Henceforth, we will discuss the behavior of numerical schemes with \( g/\ell = 1 \) and abandon the notation \( \tilde{\theta}_L, \tilde{\xi}_L \). The explicit Euler scheme [1.11] for (1.34) takes the form

\(\Theta_{EE}^{n+1} = (\mathbb{I} + \Delta t \mathbb{J}) \Theta_{EE}^n.\)

so

\(|\Theta_{EE}^{n+1}|^2 = |\Theta_{EE}^n|^2 + \Delta t^2 |\mathbb{J} \Theta_{EE}^n|^2 + 2 \Delta t \mathbb{J} \Theta_{EE}^n \cdot \Theta_{EE}^n = (1 + \Delta t^2) |\Theta_{EE}^n|^2\)

whereas with the implicit Euler scheme [1.12], we have

\((\mathbb{I} - \Delta t \mathbb{J}) \Theta_{EI}^{n+1} = \Theta_{EI}^n\)

and

\(|(\mathbb{I} - \Delta t \mathbb{J}) \Theta_{EI}^{n+1}|^2 = |\Theta_{EI}^{n+1}|^2 + \Delta t^2 |\mathbb{J} \Theta_{EI}^{n+1}|^2 - 2 \Delta t \mathbb{J} \Theta_{EI}^{n+1} \cdot \Theta_{EI}^{n+1} = (1 + \Delta t^2) |\Theta_{EI}^{n+1}|^2 = |\Theta_{EI}^n|^2.\)

Therefore, the explicit Euler scheme makes energy increase; it is energetically unstable, whereas the implicit Euler scheme dissipates energy, so it is energetically stable. For both cases, this is somewhat unsatisfying, since energy is conserved in the continuous problem. The Crank-Nicolson scheme

\((\mathbb{I} - \frac{\Delta t}{2} \mathbb{J}) \Theta_{CN}^{n+1} = (\mathbb{I} + \frac{\Delta t}{2} \mathbb{J}) \Theta_{CN}^n\)

fulfills the criterion: it preserves energy because \( |\Theta_{CN}^{n+1}|^2 = |\Theta_{CN}^n|^2 \), with the same numerical cost as the implicit Euler scheme.

This discussion allows us to effectively understand the behavior and the properties of the different schemes, even if for the linear problem, its value is limited, since, as mentioned earlier, the exact solution is well known. With these remarks in mind, we can return to the nonlinear problem. In order to construct well-performing schemes,
