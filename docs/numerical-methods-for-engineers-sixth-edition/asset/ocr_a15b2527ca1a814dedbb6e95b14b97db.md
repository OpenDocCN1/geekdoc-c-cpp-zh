25.17 If water is drained from a vertical cylindrical tank by opening a valve at the base, the water will flow fast when the tank is full and slow down as it continues to drain. As it turns out, the rate at which the water level drops is:

\(\frac{dy}{dt} = -k\sqrt{y}\)

where \(k\) is a constant depending on the shape of the hole and the cross-sectional area of the tank and drain hole. The depth of water \(y\) is measured in meters and the time \(t\) in minutes. If \(k = 0.06\), determine how long it takes the tank to drain if the fluid level is initially 3 m. Solve by applying Euler’s equation and writing a computer program or using Excel. Use a step of 0.5 minutes.

![](bbox=[0.58, 0.06, 0.82, 0.25])

**Figure P25.20** A spherical tank.

25.18 The following is an initial value, second-order differential equation:

\(\frac{d^2x}{dt^2} + (5x)\frac{dx}{dt} + (x + 7)\sin(\omega t) = 0\)

where
\(\frac{dx}{dt}(0) = 1.5 \text{ and } x(0) = 6\)

Note that \(\omega = 1\). Decompose the equation into two first-order differential equations. After the decomposition, solve the system from \(t = 0\) to 15 and plot the results.

25.19 Assuming that drag is proportional to the square of velocity, we can model the velocity of a falling object like a parachutist with the following differential equation:

\(\frac{dv}{dt} = g - \frac{c_d}{m}v^2\)

where \(v\) is velocity (m/s), \(t\) = time (s), \(g\) is the acceleration due to gravity (9.81 m/s²), \(c_d\) = a second-order drag coefficient (kg/m), and \(m\) = mass (kg). Solve for the velocity and distance fallen by a 90-kg object with a drag coefficient of 0.225 kg/m. If the initial height is 1 km, determine when it hits the ground. Obtain your solution with (a) Euler’s method and (b) the fourth-order RK method.

25.20 A spherical tank has a circular orifice in its bottom through which the liquid flows out (Fig. P25.20). The flow rate through the hole can be estimated as

\(Q_{out} = C A \sqrt{2gH}\)

where \(Q_{out}\) = outflow (m³/s), \(C\) = an empirically-derived coefficient, \(A\) = the area of the orifice (m²), \(g\) = the gravitational constant (9.81 m/s²), and \(H\) = the depth of liquid in the tank. Use one of the numerical methods described in this chapter to determine how long it will take for the water to flow out of a 3-m diameter tank with an initial height of 2.75 m. Note that the orifice has a diameter of 3 cm and \(C = 0.55\).

25.21 The logistic model is used to simulate population as in

\(\frac{dp}{dt} = k_{gm} (1 - p/p_{max}) p\)

where \(p\) = population, \(k_{gm}\) = the maximum growth rate under unlimited conditions, and \(p_{max}\) = the carrying capacity. Simulate the world’s population from 1950 to 2000 using one of the numerical methods described in this chapter. Employ the following initial conditions and parameter values for your simulation: \(p_0\) (in 1950) = 2555 million people, \(k_{gm} = 0.026\)/yr, and \(p_{max}\) = 12,000 million people. Have the function generate output corresponding to the dates for the following population data. Develop a plot of your simulation along with the data.

| t | 1950 | 1960 | 1970 | 1980 | 1990 | 2000 |
|---|---|---|---|---|---|---|
| p | 2555 | 3040 | 3708 | 4454 | 5276 | 6079 |

25.22 Suppose that a projectile is launched upward from the earth’s surface. Assume that the only force acting on the object is the downward force of gravity. Under these conditions, a force balance can be used to derive,

\(\frac{dv}{dt} = -g(0) \frac{R^2}{(R + x)^2}\)

where \(v\) = upward velocity (m/s), \(t\) = time (s), \(x\) = altitude (m) measured upwards from the earth’s surface, \(g(0)\) = the gravitational acceleration at the earth’s surface (\(\cong 9.81\) m/s²), and \(R\) = the earth’s radius (\(\cong 6.37 \times 10^6\) m). Recognizing that \(dx/dt = v\), use Euler’s method to determine the maximum height that would be obtained if \(v(t=0) = 1400\) m/s.

25.23 The following function exhibits both flat and steep regions over a relatively short \(x\) range:

\(f(x) = \frac{1}{(x - 0.3)^2 + 0.01} + \frac{1}{(x - 0.9)^2 + 0.04} - 6\)

Determine the value of the definite integral of this function between \(x = 0\) and 1 using an adaptive RK method.