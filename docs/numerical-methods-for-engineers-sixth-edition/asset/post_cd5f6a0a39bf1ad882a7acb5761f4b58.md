
![](img/fc7b42e05f5134f23c6670046af93d32_854_0.png)

![](img/fc7b42e05f5134f23c6670046af93d32_854_1.png)

![](img/fc7b42e05f5134f23c6670046af93d32_854_2.png)

where h = depth (m), t = time (s), d = pipe diameter (m), A(h) = pond surface area as a function of depth of pond (m^2), g = gravitational constant (= 9.81 m/s^2), and e = depth of pipe outlet below the pond bottom (m). Based on the following area-depth table, solve this differential equation to determine how long it takes for the pond to empty given that h(0) = 6 m, d = 0.25 m, e = 1 m.

| h/m | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
| A(h)/10^4 m^2 | 1.17 | 0.97 | 0.67 | 0.45 | 0.32 | 0.18 | 0 |

P = 1 kip, L = 10 ft. Compare your numerical results to the analytical solution.

```
y = \frac{PLx^2}{2EI} + \frac{Px^3}{6EI}
```

### 28.29 Engineers and scientists use mass-spring models to gain insight into the dynamics of structures under the influence of disturbances such as earthquakes. Figure P28.29 shows such a representation for a three-story building. For this case, the analysis is limited to horizontal motion of the structure. Force balances can be developed for this system as

```
(k_1 + k_2 - \omega^2) X_1 - \frac{k_2}{m_1} X_2 = 0
- \frac{k_2}{m_2} X_1 + (k_2 + k_3 - \omega^2) X_2 - \frac{k_3}{m_2} X_3 = 0
- \frac{k_3}{m_3} X_2 + (k_3 - \omega^2) X_3 = 0
```

### 28.27 The basic differential equation of the elastic curve for a uniformly loaded beam (Fig. P28.27) is given as

```
EI \frac{d^2y}{dx^2} = \frac{wLx}{2} - \frac{wx^2}{2}
```

where E = the modulus of elasticity and I = the moment of inertia. Solve for the deflection of the beam using (a) the finite-difference approach (Δx = 2 ft) and (b) the shooting method. The following parameter values apply: E = 30,000 ksi, I = 500 in^4, w = 1 kip/ft, L = 10 ft. Compare your numerical results to the analytical solution.

Determine the eigenvalues and eigenvectors and graphically represent the modes of vibration for the structure by displaying the amplitudes versus height for each of the eigenvectors. Normalize the amplitudes so that the displacement of the third floor is one.

```
y = \frac{wLx^3}{12EI} - \frac{wx^4}{24EI} - \frac{wL^3x}{24EI}
```

### 28.28 A pond drains through a pipe as shown in Fig. P28.28. Under a number of simplifying assumptions, the following differential equation describes how depth changes with time:

```
\frac{dh}{dt} = - \frac{\pi d^2}{4A(h)} \sqrt{2g(h + e)}
```

### 28.30 Under a number of simplifying assumptions, the steady-state height of the water table in a one-dimensional, unconfined groundwater aquifer (Fig. P28.30) can be modeled with the following 2nd-order ODE,

```
K h \frac{d^2 h}{dx^2} + N = 0
```

![](img/fc7b42e05f5134f23c6670046af93d32_855_0.png)

where x = distance (m), K = hydraulic conductivity [m/d], h = height of the water table [m], h̄ = the average height of the water table [m], and N = infiltration rate [m/d]. Solve for the height of the water table for x = 0 to 1000 m where h(0) = 10 m and h(1000) = 5 m. Use the following parameter values: K = 1 m/d and N = 0.1 m/d. Set the average height of the water table as the average of the boundary conditions. Obtain your solution with (a) the shooting method and (b) the finite-difference method (Δx = 100 m).

### 28.31 In Prob. 28.30, a linearized groundwater model was used to simulate the height of the water table for an unconfined aquifer. A more realistic result can be obtained by using the following nonlinear ODE:

```
\frac{d}{dx} \left( K h \frac{dh}{dx} \right) + N = 0
```

where x = distance (m), K = hydraulic conductivity [m/d], h = height of the water table [m], and N = infiltration rate [m/d]. Solve for the height of the water table for the same as in Prob. 28.30. That is solve from x = 0 to 1000 m with h(0) = 10 m, h(1000) = 5 m, K = 1 m/d, and N = 0.1 m/d. Obtain your solution with (a) the shooting method and (b) the finite-difference method (Δx = 100 m).

### 28.32 The Lotka-Volterra equations described in Sec. 28.2 have been refined to include additional factors that impact predator-prey dynamics. For example, over and above predation, prey population can be limited by other factors such as space. Space limitation can be incorporated into the model as a carrying capacity (recall the logistic model described in Prob. 28.16) as in

```
\frac{dx}{dt} = a \left( 1 - \frac{x}{K} \right) x - bxy
```

```
\frac{dy}{dt} = -cy + dxy
```

where K = the carrying capacity. Use the same parameter values and initial conditions as in Sec. 28.2 to integrate these equations from t = 0 to 100 using ode45.

- (a) Employ a very large value of K = 10^4 to validate that you obtain the same results as in Sec. 28.2.
- (b) Compare (a) with the more realistic carrying capacity of K = 20,000. Discuss your results.

### 28.33 The growth of floating, unicellular algae below a sewage treatment plant discharge can be modeled with the following simultaneous ODEs:

```
\frac{da}{dt} = [k_g(n, p) - k_d - k_a] a
\frac{dn}{dt} = r_n k_c c - r_n k_g(n, p) a
\frac{dp}{dt} = r_p k_c c - r_p k_g(n, p) a
\frac{dc}{dt} = r_c k_d a - k_c c
```

where t = travel time [d], a = algal chlorophyll concentration [μgA/L], n = inorganic nitrogen concentration [μgN/L], p = inorganic phosphorus concentration [μgP/L], c = detritus concentration [μgD/L], k_d = algal death rate [1/d], k_a = algal settling rate [1/d], k_c = detrital hydrolysis rate [1/d], r_n = nitrogen-to-carbon ratio [μgN/μgC], r_p = phosphorus-to-carbon ratio [μgP/μgC], r_c = nitrogen-to-carbon ratio [μgN/μgC], k_g(n, p) = algal growth rate [1/d], which can be computed with

```
k_g(n, p) = k_m \min \left\{ \frac{p}{k_p + p}, \frac{n}{k_n + n} \right\}
```

where k_m = the algal growth rate at excess nutrient levels [1/d], k_p = the phosphorus half-saturation constant [μgP/L], and k_n = the nitrogen half-saturation constant [μgN/L]. Use the ode45 and ode15s functions to solve these equations from t = 0 to 20 d given the initial conditions a = 1, n = 4000, p = 400, and c = 0. Note that the parameters are k_m = 0.1, k_d = 0.05, k_a = 0.025, r_n = 0.18, r_p = 0.08333, r_m = 7.2, r_c = 1, k_c = 0.5, k_p = 2, and k_n = 1.8. Develop plots of both solutions and interpret the results.

### 28.34 The following ODEs have been proposed as a model of an epidemic:

```
\frac{dS}{dt} = -aSI
\frac{dI}{dt} = aSI - rI
\frac{dR}{dt} = rI
```

where S = the susceptible individuals, I = the infected, R = the recovered, a = the infection rate, and r = the recovery rate. A city has 10,000 people, all of whom are susceptible.

- (a) If a single infectious individual enters the city at t = 0, compute the progression of the epidemic until the number of infected individuals falls below 10. Use the following parameters: a = 0.002/(person-week) and r = 0.15/day. Develop time-series plots of all the state variables. Also generate a phase-plane plot of S versus I versus R.
- (b) Suppose that after recovery, there is a loss of immunity that causes recovered individuals to become susceptible. This reinfection mechanism can be computed as \(\rho R\), where \(\rho\) = the reinfection rate. Modify the model to include this mechanism and repeat the computations in (a) using \(\rho = 0.015/d\).

## Electrical Engineering

### 28.35 Perform the same computation as in the first part of Sec. 28.3, but with R = 0.025 \(\Omega\).

### 28.36 Solve the ODE in the first part of Sec. 8.3 from t = 0 to 0.5 using numerical techniques if q = 0.1 and i = -3.281515 at t = 0. Use an R = 50 along with the other parameters from Sec. 8.3.

### 28.37 For a simple RL circuit, Kirchhoff's voltage law requires that (if Ohm's law holds)

\(L \frac{di}{dt} + Ri = 0\)

where i = current, L = inductance, and R = resistance. Solve for i if L = 1, R = 1.5, and i(0) = 0.5. Solve this problem analytically and with a numerical method. Present your results graphically.

### 28.38 In contrast to Prob. 28.37, real resistors may not always obey Ohm's law. For example, the voltage drop may be nonlinear and the circuit dynamics is described by a relationship such as

\(L \frac{di}{dt} + R \left[ \frac{i}{I} - \left( \frac{i}{I} \right)^3 \right] = 0\)

where all other parameters are as defined in Prob. 28.37 and I is a known reference current equal to 1. Solve for i as a function of time under the same conditions as specified in Prob. 28.37.

### 28.39 Develop an eigenvalue problem for an LC network similar to the one in Fig. 28.14, but with only two loops. That is, omit the \(i_3\) loop. Draw the network, illustrating how the currents oscillate in their primary modes.

### 28.40 Just as Fourier's law and the heat balance can be employed to characterize temperature distribution, analogous relationships are available to model field problems in other areas of engineering. For example, electrical engineers use a similar approach when modeling electrostatic fields. Under a number of simplifying assumptions, an analog of Fourier's law can be represented in one-dimensional form as

\(D = -\epsilon \frac{dV}{dx}\)

where D is called the electric flux density vector, \(\epsilon\) = permittivity of the material, and V = electrostatic potential. Similarly, a Poisson equation for electrostatic fields can be represented in one dimension as

\(\frac{d^2 V}{dx^2} = -\frac{\rho_v}{\epsilon}\)

where \(\rho_v\) = charge density. Use the finite-difference technique with \(\Delta x = 2\) to determine V for a wire where V(0) = 1000, V(20) = 0, \(\epsilon = 2\), L = 20, and \(\rho_v = 30\).

## Mechanical/Aerospace Engineering

### 28.41 Perform the same computation as in Sec. 28.4 but for a 1-m-long pendulum.

### 28.42 The rate of cooling of a body can be expressed as

\(\frac{dT}{dt} = -k(T - T_a)\)

where T = temperature of the body (\(^\circ\)C), \(T_a\) = temperature of the surrounding medium (\(^\circ\)C), and k = the proportionality constant (min\(^{-1}\)). Thus, this equation specifies that the rate of cooling is proportional to the difference in temperature between the body and the surrounding medium. If a metal ball heated to 90\(^\circ\)C is dropped into water that is held at a constant temperature of \(T_a\) = 20\(^\circ\)C, use a numerical method to determine how long it takes the ball to cool to 40\(^\circ\)C if k = 0.25 min\(^{-1}\).

### 28.43 The rate of heat flow (conduction) between two points on a cylinder heated at one end is given by

\(\frac{dQ}{dt} = \lambda A \frac{dT}{dx}\)

where \(\lambda\) = a constant, A = the cylinder's cross-sectional area, Q = heat flow, T = temperature, t = time, and x = distance from the heated end. Because the equation involves two derivatives, we will simplify this equation by letting

\(\frac{dT}{dx} = \frac{100(L-x)(20-t)}{100-xt}\)

where L is the length of the rod. Combine the two equations and compute the heat flow for t = 0 to 25 s. The initial condition is Q(0) = 0 and the parameters are \(\lambda = 0.5\) cal/(cm·s), A = 12 cm\(^2\), L = 20 cm, and x = 2.5 cm. Plot your results.

### 28.44 Repeat the falling parachutist problem (Example 1.2), but with the upward force due to drag as a second-order rate:

\(F_d = -cv^2\)
