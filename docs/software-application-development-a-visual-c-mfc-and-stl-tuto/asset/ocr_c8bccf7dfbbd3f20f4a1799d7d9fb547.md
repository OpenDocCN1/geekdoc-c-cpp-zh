![](bbox=[0.195, 0.085, 0.805, 0.245])

FIGURE 22.2 Block diagram representation of the state and output equations (22.18) where all block operations are vector functions and output signals are (column) vectors. (From Ogata, K., Modern Control Engineering, 4th edn., Prentice Hall, Upper Saddle River, NJ, 2002).

The reader will notice that all input and output signals of the diagram entering or emanating from blocks are column vectors: u(t) (m x 1), x(t) (n x 1), x(t) (n x 1), and y(t) (m x 1). The gain operations, through matrices A(t), B(t), C(t), and D(t), are all applied to their input vectors as shown in (22.18) and, hence, result in vector output. In this form, the system represented by (22.17) can be constructed as follows:

F(q(t)) = q(t) - f(q(t)) = \(\begin{bmatrix} q_0(t) \\ q_1(t) \\ q_2(t) \\ q_3(t) \\ q_4(t) \\ q_5(t) \\ q_6(t) \\ q_7(t) \end{bmatrix} - \begin{bmatrix} u(t) \\ B(t)u(t) \\ A(t)x(t) \\ \dot{x}(t) \\ x(t) \\ D(t)u(t) \\ C(t)x(t) \\ y(t) \end{bmatrix} = \mathbf{0}\) (22.19)

where x(t) in (22.17) is replaced by the generalized output signal vector q(t) to avoid confusion with the state vector x(t) used in (22.18) and is composed of components q_i(t), where the index i is that of a block that produces an output signal (here i ∈ [0, 7], since block eight does not produce an output signal and, hence, is not part of the system of equations). This approach allows the system (22.18), cast as a set of 4n + 3m + r simultaneous equations (22.19), to be computed for the output signal vector q(t) using Newton's method.

However, as far as the state equations are concerned, alternative methods exist for their computation. The time-invariant (A, B ≠ f(t)) nonhomogeneous state equation is

\(\dot{x}(t) = Ax(t) + Bu(t)\) (22.20)

and Ogata [1] shows that the solution to this may be written as

\(x(t) = e^{A(t-t_0)}x(t_0) + \int_{t_0}^{t} e^{A(t-\tau)}Bu(\tau)d\tau\) (22.21)