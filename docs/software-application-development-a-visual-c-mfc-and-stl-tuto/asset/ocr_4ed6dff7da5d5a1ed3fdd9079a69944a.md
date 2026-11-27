where block numbers are written below the blocks and signals \(x_i(t)\), for \(i \in [0, s-1]\), are written beneath the block output connections.

The system of the form of (23.1) may be written as follows:

\(\begin{bmatrix} F_0(\boldsymbol{x}(t)) \\ F_1(\boldsymbol{x}(t)) \\ F_2(\boldsymbol{x}(t)) \\ F_3(\boldsymbol{x}(t)) \\ F_4(\boldsymbol{x}(t)) \end{bmatrix} = \begin{bmatrix} x_0(t) \\ x_1(t) \\ x_2(t) \\ x_3(t) \\ x_4(t) \end{bmatrix} - \begin{bmatrix} f_0(t) \\ f_1(t) \\ f_2(t) \\ f_3(t) \\ f_4(t) \end{bmatrix} = \begin{bmatrix} x_0(t) - u(t) \\ x_1(t) - x_0(t) - x_2(t) \\ x_2(t) - \int x_1(t) dt \\ x_3(t) \\ x_3(t) - k_3 x_2(t) \end{bmatrix} = \mathbf{0} \tag{23.13}\)

where the second equation \(x_1(t) - x_0(t) - x_2(t) = 0\) represents the ODE (23.11) and the other equations complete the signal-function description. The solution vector \(\boldsymbol{x}(t)\) to (23.13) may then be obtained from \(\mathbf{n} \in \mathbf{w}(\cdot)\) for each time-step \(t \in [t_0, t_f]\) of the simulation, where \(x_1(t)\) represents the solution \(y(t)\) given by (23.12). The developer may experiment with different signal generation functions \(u(t)\), including constant, linear, and sinusoidal forms, and observe the resultant output of \(y(t)\). For example, if the input signal \(u(t) = 2t\) and \(y(0) = 0\), then as described earlier, \(y(t) \to t\) as \(t \to \infty\), as shown in Figure 23.7a and b.

However, if \(u(t) = c_1\), where \(c_1\) is a constant, then the ODE

\(\dot{y}(t) = -2y(t) + c_1 \tag{23.14}\)

may be solved analytically to yield

\(y(t) = \frac{c_1}{2} + (c_1 c_2 - c_1) e^{-2t} \tag{23.15}\)

where \(c_2\) and \(c_1\) are constants of integration. As \(t \to \infty\), \(y(t) \to c_1/2\), as shown in Figure 23.8 where here \(u(t) = c_1 = 1\).

![](bbox=[0.106, 0.605, 0.893, 0.855])

**FIGURE 23.7** (a) Computed solution \(y(t)\) (23.12) of ODE (23.11), with \(u(t) = 2t\), \(y(0) = 0\), and \(\delta t = 10^{-1}\) s, for \(t \in [0, 5.0]\).