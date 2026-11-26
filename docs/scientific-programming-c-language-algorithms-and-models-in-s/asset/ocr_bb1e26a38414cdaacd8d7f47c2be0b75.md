case of the velocity we no longer start from the time \( t_n \), but rather from time \( t_{n+\frac{1}{2}} \), and, moving of the usual time step \( \Delta t \), we reach time \( t_{n+\frac{3}{2}} \). Therefore, the tangent of \( x(t) \) is calculated in the midpoint of the interval (dotted line), and it is used to move from time \( t_n \) to time \( t_{n+1} \) (dashed line). Note that for sufficiently regular trajectories, the midpoint method is very similar to the leapfrog method.

# Hands on 9.4 - Midpoint and leapfrog

![](bbox=[0.1, 0.28, 0.25, 0.35])

Repeat the studies you carried out for the Euler and the Euler-Cromer method in the case of the midpoint method and of the leapfrog method. Compare the results. Obviously all these methods have a serious limitation in common.

# 9.2.3 Physical results of a simple integration

We now discuss some first results obtained by numerically integrating the equations of the harmonic oscillator. In Section 9.4 we analyze a program computing the quantities we define here. A very careful student should already have obtained the results we are about to discuss (actually we only examine some facts which are observed with a numerical integration).

First of all, we chose the parameters of the problem. We gave \( \omega_0^2 \) (as mentioned before, \( K \) and \( m \) only appear through their ratio in the problem, so the physical system is characterized by just one free parameter), fix the initial conditions and choose the value of \( \Delta t \). Moreover, we want to follow the integration up to a fixed given time indicated by \( \bar{t} \). In the following example, we have \( \omega_0^2 = 3 \), \( x(t=0) = 2 \), \( v(t=0) = 1 \), \( \Delta t = 0.01 \), \( \bar{t} = 100 \).

Figure 9.4 shows a plot of \( x(t) \) and \( v(t) \), obtained by integrating the equations with the Euler method (with the parameters we have given before). The result is obviously a disaster. The two curves, that in the limit \( \Delta t \longrightarrow 0 \) should be two sinusoids, now show a motion with growing amplitude. In less than 30 periods, the motion amplitude has become four times its original size. Also note that the period \( T \) does not vary precisely at these time scales.

At first sight, the results shown in Figure 9.5, obtained in the same conditions, but integrated with the Euler-Cromer method, seem to be more reassuring. The amplitudes of \( x(t) \) and \( v(t) \), and the period, appear to be