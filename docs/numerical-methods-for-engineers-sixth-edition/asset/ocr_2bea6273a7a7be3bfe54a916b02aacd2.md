# PROBLEMS

4.1 The Maclaurin series expansion for cos x is

cos x = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \frac{x^6}{6!} + \frac{x^8}{8!} - \cdots

Starting with the simplest version, cos x = 1, add terms one at a time to estimate cos(\pi/3). After each new term is added, compute the true and approximate percent relative errors. Use your pocket calculator to determine the true value. Add terms until the absolute value of the approximate error estimate falls below an error criterion conforming to two significant figures.

4.2 Perform the same computation as in Prob. 4.1, but use the Maclaurin series expansion for the sin x to estimate sin(\pi/3).

4.3 The following infinite series can be used to approximate e^x:

e^x = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \cdots + \frac{x^n}{n!}

(a) Prove that this Maclaurin series is a special case of the Taylor series expansion [(Eq. (4.7)] with x_0 = 0 and h = x.
(b) Use the Taylor series to estimate f(x) = e^{-x} at x_{i+1} = 1 for x_i = 0.2. Employ the zero-, first-, second-, and third-order versions and compute the |\epsilon_t| for each case.

4.4 Use zero- through fourth-order Taylor series expansions to predict f(2.5) for f(x) = ln x using a base point at x = 1. Compute the true percent relative error \epsilon_t for each approximation. Discuss the meaning of the results.

4.5 Use zero- through third-order Taylor series expansions to predict f(3) for

f(x) = 25x^3 - 6x^2 + 7x - 88

using a base point at x = 1. Compute the true percent relative error \epsilon_t for each approximation.

4.6 Use forward and backward difference approximations of O(h) and a centered difference approximation of O(h^2) to estimate the first derivative of the function examined in Prob. 4.5. Evaluate the derivative at x = 2 using a step size of h = 0.2. Compare your results with the true value of the derivative. Interpret your results on the basis of the remainder term of the Taylor series expansion.

4.7 Use a centered difference approximation of O(h^2) to estimate the second derivative of the function examined in Prob. 4.5. Perform the evaluation at x = 2 using step sizes of h = 0.25 and 0.125. Compare your estimates with the true value of the second derivative. Interpret your results on the basis of the remainder term of the Taylor series expansion.

4.8 The Stefan-Boltzmann law can be employed to estimate the rate of radiation of energy H from a surface, as in

H = A e \sigma T^4

where H is in watts, A = the surface area (m^2), e = the emissivity (dimensionless), \sigma = a universal constant called the Stefan-Boltzmann constant (5.67 x 10^{-8} W m^{-2} K^{-4}), and T = absolute temperature (K). Determine the error of H for a steel plate with A = 0.15 m^2, e = 0.90, and T = 650 \pm 20. Compare your results with the exact error. Repeat the computation but with T = 650 \pm 40. Interpret your results.

4.9 Repeat Prob. 4.8 but for a copper sphere with radius r = 0.15 \pm 0.01 m, e = 0.90 \pm 0.05, and T = 550 \pm 20.

4.10 Recall that the velocity of the falling parachutist can be computed by [Eq. (1.10)]:

v(t) = \frac{gm}{c} (1 - e^{-(c/m)t})

Use a first-order error analysis to estimate the error of v at t = 6, if g = 9.8 and m = 50 but c = 12.5 \pm 1.5.

4.11 Repeat Prob. 4.10 with g = 9.8, t = 6, c = 12.5 \pm 1.5, and m = 50 \pm 2.

4.12 Evaluate and interpret the condition numbers for

(a) f(x) = \sqrt{x} - 1 + 1 for x = 100001
(b) f(x) = e^x - x for x = 10
(c) f(x) = \sqrt{x^2 + 1} - x for x = 300
(d) f(x) = \frac{e^{-x}}{x} for x = 0.001
(e) f(x) = 1 + cos x for x = 1.0001\pi

4.13 Employing ideas from Sec. 4.2, derive the relationships from Table 4.3.

4.14 Prove that Eq. (4.4) is exact for all values of x if f(x) = ax^2 + bx + c.

4.15 Manning's formula for a rectangular channel can be written as

Q = \frac{1}{n} \frac{(BH^{5/3})}{(B + 2H)^{2/3}} \sqrt{S}

where Q = flow (m^3/s), n = a roughness coefficient, B = width (m), H = depth (m), and S = slope. You are applying this formula to a stream where you know that the width = 20 m and the depth = 0.3 m. Unfortunately, you know the roughness and the slope to only a \pm 10% precision. That is, you know that the roughness is about 0.03 with a range from 0.027 to 0.033 and the slope is 0.0003 with a range from 0.00027 to 0.00033. Use a first-order