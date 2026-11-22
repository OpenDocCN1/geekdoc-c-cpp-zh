26.4 Solve the following initial-value problem over the interval from t = 2 to 3:

dy/dt = -0.5y + e^-t

Use the non-self-starting Heun method with a step size of 0.5 and initial conditions of y(1.5) = 5.222138 and y(2.0) = 4.143883. Iterate the corrector to εs = 0.1%. Compute the true percent relative errors εt for your results based on the analytical solution.
26.5 Repeat Prob. 26.4, but use the fourth-order Adams method. [Note: y(0.5) = 8.132548 and y(1.0) = 6.542609.] Iterate the corrector to εs = 0.01%.

![](bbox=[0.52, 0.05, 0.95, 0.25])

26.6 Solve the following initial-value problem from t = 4 to 5:

dy/dt = -2y/t

Use a step size of 0.5 and initial values of y(2.5) = 0.48, y(3) = 0.333333, y(3.5) = 0.244898, and y(4) = 0.1875. Obtain your solutions using the following techniques: (a) the non-self-starting Heun method (εs = 1%), and (b) the fourth-order Adams method (εs = 0.01%). [Note: The exact answers obtained analytically are y(4.5) = 0.148148 and y(5) = 0.12.] Compute the true percent relative errors εt for your results.

26.7 Solve the following initial-value problem from x = 0 to x = 0.75:

dy/dx = yx^2 - y

Use the non-self-starting Heun method with a step size of 0.25. If y(0) = 1, employ the fourth-order RK method with a step size of 0.25 to predict the starting value at y(0.25).
26.8 Solve the following initial-value problem from t = 1.5 to t = 2.5:

dy/dt = -2y / (1+t)

Use the fourth-order Adams method. Employ a step size of 0.5 and the fourth-order RK method to predict the start-up values if y(0) = 2.

26.9 Develop a program for the implicit Euler method for a single linear ODE. Test it by duplicating Prob. 26.1b.
26.10 Develop a program for the implicit Euler method for a pair of linear ODEs. Test it by solving Eq. (26.6).
26.11 Develop a user-friendly program for the non-self-starting Heun method with a predictor modifier. Employ a fourth-order RK method to compute starter values. Test the program by duplicating Example 26.4.
26.12 Use the program developed in Prob. 26.11 to solve Prob. 26.7.

26.13 Consider the thin rod of length l moving in the x-y plane as shown in Fig. P26.13. The rod is fixed with a pin on one end and a mass at the other. Note that g = 9.81 m/s^2 and l = 0.5 m. This system can be solved using

d^2θ/dt^2 - (g/l)θ = 0

Let θ(0) = 0 and dθ/dt(0) = 0.25 rad/s. Solve using any method studied in this chapter. Plot the angle versus time and the angular velocity versus time. (Hint: Decompose the second-order ODE.)
26.14 Given the first-order ODE

dx/dt = -700x - 1000e^-t
x(t = 0) = 4

Solve this stiff differential equation using a numerical method over the time period 0 ≤ t ≤ 5. Also solve analytically and plot the analytic and numerical solution for both the fast transient and slow transition phase of the timescale.
26.15 The following second-order ODE is considered to be stiff

d^2y/dx^2 = -1000 dy/dx - 1000y

Solve this differential equation (a) analytically and (b) numerically for x = 0 to 0.5. For (b) use an implicit approach with h = 0.5. Note that the initial conditions are y(0) = 1 and y'(0) = 0. Display both results graphically.
26.16 Solve the following differential equation from t = 0 to 1

dy/dt = -10y

with the initial condition y(0) = 1. Use the following techniques to obtain your solutions: (a) analytically, (b) the explicit Euler method, and (c) the implicit Euler method. For (b) and (c) use h = 0.1 and 0.2. Plot your results.