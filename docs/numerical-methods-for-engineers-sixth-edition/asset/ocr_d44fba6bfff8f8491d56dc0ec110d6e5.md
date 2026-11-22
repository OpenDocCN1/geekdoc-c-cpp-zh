\( d = \frac{\int_0^D \rho g z w(z) (D - z) \, dz}{\int_0^D \rho g w(z) (D - z) \, dz} \)

Use Simpson's rule to compute \(\bar{d}\), and check the results with your computer program for the trapezoidal rule.

24.24 To estimate the size of a new dam, you have to determine the total volume of water (m\(^3\)) that flows down a river in a year's time. You have available the following long-term average data for the river:

| Date | Mid-Jan | Mid-Feb | Mid-Mar | Mid-Apr | Mid-June | Mid-Sept | Mid-Oct | Mid-Nov | Mid-Dec |
|---|---|---|---|---|---|---|---|---|---|
| Flow, m³/s | 30 | 38 | 82 | 125 | 95 | 20 | 22 | 24 | 35 |

Determine the volume. Be careful of units, and take care to make a proper estimate of flow at the end points.

24.25 The data listed in the following table gives hourly measurements of heat flux q (cal/cm\(^2\)/h) at the surface of a solar collector. As an architectural engineer, you must estimate the total heat absorbed by a 150,000-cm\(^2\) collector panel during a 14-h period. The panel has an absorption efficiency \(\epsilon_{ab}\) of 45%. The total heat absorbed is given by

\( h = \epsilon_{ab} \int_0^t q A \, dt \)

where A = area and q = heat flux.

| t | 0 | 2 | 4 | 6 | 8 | 10 | 12 | 14 |
|---|---|---|---|---|---|---|---|---|
| q | 0.10 | 5.32 | 7.80 | 8.00 | 8.03 | 6.27 | 3.54 | 0.20 |

24.26 The heat flux q is the quantity of heat flowing through a unit area of material per unit time. It can be computed with Fourier's law,

\( J = -k \frac{dT}{dx} \)

where J has units of J/m\(^2\)s or W/m\(^2\) and k is a coefficient of thermal conductivity that parametrizes the heat-conducting properties of the material and has units of W/(°C · m). T = temperature (°C); and x = distance (m) along the path of heat flow. Fourier's law is used routinely by architectural engineers to determine heat flow through walls. The following temperatures are measured from the surface (x = 0) into a stone wall:

| x, m | 0 | 0.08 | 0.16 |
|---|---|---|---|
| T, °C | 20 | 17 | 15 |

If the flux at x = 0 is 60 W/m\(^2\), compute k.

24.27 The horizontal surface area \(A_s\) (m\(^2\)) of a lake at a particular depth can be computed from volume by differentiation,

\( A_s(z) = -\frac{dV}{dz}(z) \)

where V = volume (m\(^3\)) and z = depth (m) as measured from the surface down to the bottom. The average concentration of a substance that varies with depth \(\bar{c}\) (g/m\(^3\)) can be computed by integration

\( \bar{c} = \frac{\int_0^Z c(z) A_s(z) \, dz}{\int_0^Z A_s(z) \, dz} \)

where Z = the total depth (m). Determine the average concentration based on the following data:

| z, m | 0 | 4 | 8 | 12 | 16 |
|---|---|---|---|---|---|
| V, 10³ m³ | 9.8175 | 5.1051 | 1.9635 | 0.3927 | 0.0000 |
| c, g/m³ | 10.2 | 8.5 | 7.4 | 5.2 | 4.1 |

# Electrical Engineering

24.28 Perform the same computation as in Sec. 24.3, but for the current as specified by

\( i(t) = 5e^{-125t} \sin 2\pi t \quad \text{for } 0 \le t \le T/2 \)
\( i(t) = 0 \quad \text{for } T/2 < t \le T \)

where T = 1 s. Use five-point Gauss quadrature to estimate the integral.

24.29 Repeat Prob. 24.28, but use five applications of Simpson's 1/3 rule.

24.30 Repeat Prob. 24.28, but use Romberg integration to \(\epsilon_s = 1\%\).

24.31 Faraday's law characterizes the voltage drop across an inductor as

\( V_L = L \frac{di}{dt} \)

where \(V_L\) = voltage drop (V), L = inductance (in henrys; 1 H = 1 V · s/A), i = current (A), and t = time (s). Determine the voltage drop as a function of time from the following data for an inductance of 4 H.

| t | 0 | 0.1 | 0.2 | 0.3 | 0.5 | 0.7 |
|---|---|---|---|---|---|---|
| i | 0 | 0.16 | 0.32 | 0.56 | 0.84 | 2.0 |

24.32 Based on Faraday's law (Prob. 24.31), use the following voltage data to estimate the inductance in henrys if a current of 2 A is passed through the inductor over 400 milliseconds.

| t, ms | 0 | 10 | 20 | 40 | 60 | 80 | 120 | 180 | 280 | 400 |
|---|---|---|---|---|---|---|---|---|---|---|
| V, volts | 0 | 18 | 29 | 44 | 49 | 46 | 35 | 26 | 15 | 7 |

24.33 Suppose that the current through a resistor is described by the function

\( i(t) = (60 - t)^2 + (60 - t) \sin(\sqrt{t}) \)