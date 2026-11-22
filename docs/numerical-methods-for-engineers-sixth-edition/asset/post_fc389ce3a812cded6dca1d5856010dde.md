
particular, the good programming habits that were outlined in Chap. 2 are extremely useful for mitigating programming blunders. In addition, there are usually simple ways to check whether a particular numerical method is working properly. Throughout this book, we discuss ways to check the results of numerical calculations.

### 4.4.2 Formulation Errors

Formulation, or model, errors relate to bias that can be ascribed to incomplete mathematical models. An example of a negligible formulation error is the fact that Newton’s second law does not account for relativistic effects. This does not detract from the adequacy of the solution in Example 1.1 because these errors are minimal on the time and space scales associated with the falling parachutist problem.

However, suppose that air resistance is not linearly proportional to fall velocity, as in Eq. (1.7), but is a function of the square of velocity. If this were the case, both the analytical and numerical solutions obtained in the Chap. 1 would be erroneous because of formulation error. Further consideration of formulation error is included in some of the engineering applications in the remainder of the book. You should be cognizant of these problems and realize that, if you are working with a poorly conceived model, no numerical method will provide adequate results.

### 4.4.3 Data Uncertainty

Errors sometimes enter into an analysis because of uncertainty in the physical data upon which a model is based. For instance, suppose we wanted to test the falling parachutist model by having an individual make repeated jumps and then measuring his or her velocity after a specified time interval. Uncertainty would undoubtedly be associated with these measurements, since the parachutist would fall faster during some jumps than during others. These errors can exhibit both inaccuracy and imprecision. If our instruments consistently underestimate or overestimate the velocity, we are dealing with an inaccuracy, or biased, device. On the other hand, if the measurements are randomly high and low, we are dealing with a question of precision.

Measurement errors can be quantified by summarizing the data with one or more well-chosen statistics that convey as much information as possible regarding specific characteristics of the data. These descriptive statistics are most often selected to represent (1) the location of the center of the distribution of the data and (2) the degree of spread of the data. As such, they provide a measure of the bias and imprecision, respectively. We will return to the topic of characterizing data uncertainty in Part Five.

Although you must be cognizant of blunders, formulation errors, and uncertain data, the numerical methods used for building models can be studied, for the most part, independently of these errors. Therefore, for most of this book, we will assume that we have not made gross errors, we have a sound model, and we are dealing with error-free measurements. Under these conditions, we can study numerical errors without complicating factors.

## PROBLEMS

4.1 The Maclaurin series expansion for cos x is

cos x = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \frac{x^6}{6!} + \frac{x^8}{8!} - \cdots

Starting with the simplest version, cos x = 1, add terms one at a time to estimate cos(\pi/3). After each new term is added, compute the true and approximate percent relative errors. Use your pocket calculator to determine the true value. Add terms until the absolute value of the approximate error estimate falls below an error criterion conforming to two significant figures.

4.2 Perform the same computation as in Prob. 4.1, but use the Maclaurin series expansion for the sin x to estimate sin(\pi/3).

4.3 The following infinite series can be used to approximate e^x:

e^x = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \cdots + \frac{x^n}{n!}

- (a) Prove that this Maclaurin series is a special case of the Taylor series expansion (Eq. (4.7)) with x_0 = 0 and h = x.
- (b) Use the Taylor series to estimate f(x) = e^{-x} at x_{i+1} = 1 for x_i = 0.2. Employ the zero-, first-, second-, and third-order versions and compute the |\epsilon_t| for each case.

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

- (a) f(x) = \sqrt{x} - 1 + 1 for x = 100001
- (b) f(x) = e^x - x for x = 10
- (c) f(x) = \sqrt{x^2 + 1} - x for x = 300
- (d) f(x) = \frac{e^{-x}}{x} for x = 0.001
- (e) f(x) = 1 + cos x for x = 1.0001\pi

4.13 Employing ideas from Sec. 4.2, derive the relationships from Table 4.3.

4.14 Prove that Eq. (4.4) is exact for all values of x if f(x) = ax^2 + bx + c.

4.15 Manning's formula for a rectangular channel can be written as

Q = \frac{1}{n} \frac{(BH^{5/3})}{(B + 2H)^{2/3}} \sqrt{S}

where Q = flow (m^3/s), n = a roughness coefficient, B = width (m), H = depth (m), and S = slope. You are applying this formula to a stream where you know that the width = 20 m and the depth = 0.3 m. Unfortunately, you know the roughness and the slope to only a \pm 10% precision. That is, you know that the roughness is about 0.03 with a range from 0.027 to 0.033 and the slope is 0.0003 with a range from 0.00027 to 0.00033. Use a first-order error analysis to determine the sensitivity of the flow prediction to each of these two factors. Which one should you attempt to measure with more precision?

4.16 If |x| < 1, it is known that

\(\frac{1}{1-x} = 1 + x + x^2 + x^3 + \cdots\)

Repeat Prob. 4.1 for this series for x = 0.1.

4.17 A missile leaves the ground with an initial velocity v_0 forming an angle \phi_0 with the vertical as shown in Fig. P4.17.

![](img/fc7b42e05f5134f23c6670046af93d32_127_0.png)

Figure P4.17

The maximum desired altitude is \alpha R where R is the radius of the earth. The laws of mechanics can be used to show that

\(\sin \phi_0 = (1 + \alpha) \sqrt{1 - \frac{\alpha}{1 + \alpha} \left(\frac{v_e}{v_0}\right)^2}\)

where v_e = the escape velocity of the missile. It is desired to fire the missile and reach the design maximum altitude within an accuracy of \(\pm 2\%\). Determine the range of values for \phi_0 if v_0/v_e = 2 and \alpha = 0.25.

4.18 To calculate a planet's space coordinates, we have to solve the function

f(x) = x - 1 - 0.5 sin x

Let the base point be a = x_i = \pi/2 on the interval [0, \pi]. Determine the highest-order Taylor series expansion resulting in a maximum error of 0.015 on the specified interval. The error is equal to the absolute value of the difference between the given function and the specific Taylor series expansion. (Hint: Solve graphically.)

4.19 Consider the function f(x) = x^3 - 2x + 4 on the interval [-2, 2] with h = 0.25. Use the forward, backward, and centered finite difference approximations for the first and second derivatives so as to graphically illustrate which approximation is most accurate. Graph all three first derivative finite difference approximations along with the theoretical, and do the same for the second derivative as well.

4.20 Derive Eq. (4.31).

4.21 Repeat Example 4.8, but for f(x) = cos(x) at x = \pi/6.

4.22 Repeat Example 4.8, but for the forward divided difference (Eq. 4.17).

4.23 Develop a well-structured program to compute the Maclaurin series expansion for the cosine function as described in Prob. 4.1. The function should have the following features:

- Iterate until the relative error falls below a stopping criterion (es) or exceeds a maximum number of iterations (maxit). Allow the user to specify values for these parameters.
- Include default values of es = (0.00001) and maxit = (100) in the event that they are not specified by the user.
- Return the estimate of cos(x), the approximate relative error, the number of iterations, and the true relative error (that you can calculate based on the built-in cosine function).
