Simpson's 1/3 rule with $h = 0.5$ can be used to estimate the second integral as

$$\int_{-2}^{1} e^{-x^2/2} dx = [1 - (-2))] \frac{0.1353 + 4(0.3247 + 0.8825 + 0.8825) + 2(0.6065 + 1) + 0.6065}{3(6)} = 2.0523$$

Therefore, the final result can be computed as

$$N(1) \cong \frac{1}{\sqrt{2\pi}}(0.0556 + 2.0523) = 0.8409$$

which represents an error of $\epsilon_i = 0.046$ percent.

The foregoing computation can be improved in a number of ways. First, higher-order formulas could be used. For example, a Romberg integration could be employed. Second, more points could be used. Press et al. (2007) explore both options in depth. Aside from infinite limits, there are other ways in which an integral can be improper. Common examples include cases where the integral is singular at either the limits or at a point within the integral. Press et al. (2007) provide a nice discussion of ways to handle these situations.

# PROBLEMS

+   22.1 Use order of $h^8$ Romberg integration to evaluate
+   $$\int_0^3 e^x dx$$
+   Compare $\epsilon_a$ and $\epsilon_t$.\n
+   22.2 Use Romberg integration to evaluate
+   $$I = \int_1^2 \left(2x + \frac{3}{x}\right)^2 dx$$
+   to an accuracy of $\epsilon_s = 0.5\%$ based on Eq. (22.9). Your results should be presented in the form of Fig. 22.3. Use the analytical solution of the integral to determine the percent relative error of the result obtained with Romberg integration. Check that $\epsilon_t$ is less than the stopping criterion $\epsilon_s$.\n
+   22.3 Use Romberg integration to evaluate
+   $$\int_0^1 \frac{e^x \sin x}{1 + x^2} dx$$
+   to an accuracy of $\epsilon_s = 0.5\%$. Your results should be presented in the form of Fig. 22.3.\n
+   22.4 Obtain an estimate of the integral from Prob. 22.2, but using two-, three-, and four-point Gauss-Legendre formulas. Compute $\epsilon_t$ for each case on the basis of the analytical solution.\n
+   22.5 Obtain an estimate of the integral from Prob. 22.1, but using two-, three-, and four-point Gauss-Legendre formulas. Compute $\epsilon_t$ for each case on the basis of the analytical solution.\n
+   22.6 Obtain an estimate of the integral from Prob. 22.3 using the five-point Gauss-Legendre formula.\n
+   22.7 Perform the computation in Examples 21.3 and 22.5 for the falling parachutist, but use Romberg integration ($\epsilon_s = 0.05\%$)\n
+   22.8 Employ two- through six-point Gauss-Legendre formulas to solve
+   $$\int_{-1}^3 \frac{1}{1 + x^2} dx$$
+   Interpret your results in light of Eq. (22.32).\n
+   22.9 Use numerical integration to evaluate the following:
+   (a) $$\int_2^\infty \frac{dx}{x(x+2)}$$
+   (b) $$\int_0^\infty e^{-y} \sin^3 y dy$$
+   (c) $$\int_0^\infty \frac{1}{(1+y^2)(1+y^{3/2})} dy$$
+   (d) $$\int_{-2}^\infty ye^{-y} dy$$