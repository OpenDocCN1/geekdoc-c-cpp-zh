(e) \(\int_0^\infty \frac{1}{\sqrt{2\pi}} e^{-x^2/2} dx\)

Note that (e) is the normal distribution (recall Fig. 22.10).

22.10 Develop a user-friendly computer program for the multiple-segment (a) trapezoidal and (b) Simpson's 1/3 rule based on Fig. 22.1. Test it by integrating
\(\int_0^1 0.1(1-2x)(1 - e^{-300x(1-x)}) dx\)

Use the true value of 0.602298 to compute \(\epsilon_t\) for n = 4.

22.11 Develop a user-friendly computer program for Romberg integration based on Fig. 22.4. Test it by duplicating the results of Examples 22.3 and 22.4 and the function in Prob. 22.10.

22.12 Develop a user-friendly computer program for adaptive quadrature based on Fig. 22.5. Test it by solving Prob. 22.10.

22.13 Develop a user-friendly computer program for Gauss quadrature. Test it by duplicating the results of Examples 22.3 and 22.4 and the function in Prob. 22.10.

22.14 There is no closed form solution for the error function,
\(\text{erf}(a) = \frac{2}{\sqrt{\pi}} \int_0^a e^{-x^2} dx\)

Use the two-point Gauss quadrature approach to estimate erf(1.5). Note that the exact value is 0.966105.

22.15 The amount of mass transported via a pipe over a period of time can be computed as
\(M = \int_{t_i}^{t_2} Q(t)c(t)dt\)

where M = mass (mg), t<sub>i</sub> = the initial time (min), t<sub>2</sub> = the final time (min), Q(t) = flow rate (m<sup>3</sup>/min), and c(t) = concentration

(mg/m<sup>3</sup>). The following functional representations define the temporal variations in flow and concentration:

Q(t) = 9 + 4 cos<sup>2</sup>(0.4t)
c(t) = 5e<sup>-0.5t</sup> + 2e<sup>0.15t</sup>

Determine the mass transported between t<sub>i</sub> = 2 and t<sub>2</sub> = 8 min with Romberg integration to a tolerance of 0.1%.

22.16 The depths of a river H are measured at equally spaced distances across a channel as tabulated below. The river's cross-sectional area can be determined by integration as in
\(A_c = \int_0^c H(x) dx\)

Use Romberg integration to perform the integration to a stopping criterion of 1%.

| x, m | 0 | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 |
|---|---|---|---|---|---|---|---|---|---|
| H, m | 0 | 1.9 | 2 | 2 | 2.4 | 2.6 | - 2.25 | 1.12 | 0 |

22.17 Recall that the velocity of the free-falling parachutist with linear drag can be computed analytically as
\(v(t) = \frac{gm}{c}(1 - e^{-(c/m)t})\)

where v(t) = velocity (m/s), t = time (s), g = 9.81 m/s<sup>2</sup>, m = mass (kg), c = linear drag coefficient (kg/s). Use Romberg integration to compute how far the jumper travels during the first 8 seconds of free fall given m = 80 kg and c = 10 kg/s. Compute the answer to \(\epsilon_s = 1\%\).

22.18 Prove that Eq. (22.15) is equivalent to Boole's Rule.