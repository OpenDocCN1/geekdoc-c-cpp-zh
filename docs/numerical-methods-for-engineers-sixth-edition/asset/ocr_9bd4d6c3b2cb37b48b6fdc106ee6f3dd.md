Only one will converge for initial guesses of 2 < c < 6. Select the correct one and demonstrate why it will always work.

+   6.20 Develop a user-friendly program for the Newton-Raphson method based on Fig. 6.4 and Sec. 6.2.3. Test it by duplicating the computation from Example 6.3.

+   6.21 Develop a user-friendly program for the secant method based on Fig. 6.4 and Sec. 6.3.2. Test it by duplicating the computation from Example 6.6.

+   6.22 Develop a user-friendly program for the modified secant method based on Fig. 6.4 and Sec. 6.3.2. Test it by duplicating the computation from Example 6.8.

+   6.23 Develop a user-friendly program for Brent’s root location method based on Fig. 6.12. Test it by solving Prob. 6.6.

+   6.24 Develop a user-friendly program for the two-equation Newton-Raphson method based on Sec. 6.6.2. Test it by solving Example 6.11.

+   6.25 Use the program you developed in Prob. 6.24 to solve Probs. 6.15 and 6.16 to within a tolerance of \(\epsilon_s = 0.01\%\).

+   6.26 The “divide and average” method, an old-time method for approximating the square root of any positive number \(a\), can be formulated as
+   \(x = \frac{x + a/x}{2}\)

+   6.27 Prove that this is equivalent to the Newton-Raphson algorithm.

+   (a) Apply the Newton-Raphson method to the function \(f(x) = \tanh(x^2 - 9)\) to evaluate its known real root at \(x = 3\). Use an initial guess of \(x_0 = 3.2\) and take a minimum of four iterations.

+   (b) Did the method exhibit convergence onto its real root? Sketch the plot with the results for each iteration shown.

+   6.28 The polynomial \(f(x) = 0.0074x^4 - 0.284x^3 + 3.355x^2 - 12.183x + 5\) has a real between 15 and 20. Apply the Newton-Raphson method to this function using an initial guess of \(x_0 = 16.15\). Explain your results.

+   6.29 Use the secant method on the circle function \((x + 1)^2 + (y - 2)^2 = 16\) to find a positive real root. Set your initial guess to \(x_i = 3\) and \(x_{i-1} = 0.5\). Approach the solution from the first and fourth quadrants. When solving for \(f(x)\) in the fourth quadrant, be sure to take the negative value of the square root. Why does your solution diverge?

+   6.30 You are designing a spherical tank (Fig. P6.30) to hold water for a small village in a developing country. The volume of liquid it can hold can be computed as
+   \(V = \pi h^2 [3R - h] / 3\)

where \(V = \text{volume (m}^3\text{)}\), \(h = \text{depth of water in tank (m)}\), and \(R = \text{the tank radius (m)}\).

![](bbox=[0.55, 0.12, 0.85, 0.38])

Figure P6.30

If \(R = 3\) m, what depth must the tank be filled to so that it holds 30 m\(^3\)? Use three iterations of the Newton-Raphson method to determine your answer. Determine the approximate relative error after each iteration. Note that an initial guess of \(R\) will always converge.

+   6.31 The Manning equation can be written for a rectangular open channel as
+   \(Q = \frac{\sqrt{S}(BH)^{5/3}}{n(B + 2H)^{2/3}}\)

where \(Q = \text{flow (m}^3\text{/s)}\), \(S = \text{slope [m/m]}\), \(H = \text{depth [m]}\), and \(n = \text{the Manning roughness coefficient. Develop a fixed-point iteration scheme to solve this equation for } H \text{ given } Q = 5, S = 0.0002, B = 20, \text{ and } n = 0.03. \text{ Prove that your scheme converges for all initial guesses greater than or equal to zero.}\)