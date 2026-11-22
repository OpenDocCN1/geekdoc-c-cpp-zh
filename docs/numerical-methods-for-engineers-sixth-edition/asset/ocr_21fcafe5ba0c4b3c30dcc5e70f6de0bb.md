which reduces Eq. (14.14) to the steepest ascent method. As the iterations proceed, \alpha approaches zero and the method becomes Newton's method.

Thus, Marquardt's method offers the best of both worlds: it plods along reliably from poor starting values yet accelerates rapidly when it approaches the optimum. Unfortunately, the method still requires Hessian evaluation and matrix inversion at each step. It should be noted that the Marquardt method is primarily used for nonlinear least-squares problems.

Quasi-Newton Methods. Quasi-Newton, or variable metric, methods seek to estimate the direct path to the optimum in a manner similar to Newton's method. However, notice that the Hessian matrix in Eq. (14.14) is composed of the second derivatives of f that vary from step to step. Quasi-Newton methods attempted to avoid these difficulties by approximating H with another matrix A using only first partial derivatives of f. The approach involves starting with an initial approximation of H^-1 and updating and improving it with each iteration. The methods are called quasi-Newton because we do not use the true Hessian, rather an approximation. Thus, we have two approximations at work simultaneously: (1) the original Taylor-series approximation and (2) the Hessian approximation.

There are two primary methods of this type: the Davidon-Fletcher-Powell (DFP) and the Broyden-Fletcher-Goldfarb-Shanno (BFGS) algorithms. They are similar except for details concerning how they handle round-off error and convergence issues. BFGS is generally recognized as being superior in most cases. Rao (1996) provides details and formal statements of both the DFP and the BFGS algorithms.

# PROBLEMS

+   14.1 Find the directional derivative of f(x, y) = 2x^2 + y^2 at x = 2 and y = 2 in the direction of h = 3i + 2j.

+   14.2 Repeat Example 14.2 for the following function at the point (0.8, 1.2). f(x, y) = 2xy + 1.5y - 1.25x^2 - 2y^2 + 5

+   14.3 Given f(x, y) = 2.25xy + 1.75y - 1.5x^2 - 2y^2 Construct and solve a system of linear algebraic equations that maximizes f(x). Note that this is done by setting the partial derivatives of f with respect to both x and y to zero.

+   14.4 Start with an initial guess of x = 1 and y = 1 and apply two approaches of the steepest ascent method to f(x, y) from Prob. 14.3. (a) Start with an initial guess of x = 1 and y = 1 and apply two approaches of the steepest ascent method to f(x, y) from Prob. 14.3. (b) Construct a plot from the results of (a) showing the path of the search.

+   14.5 Find the gradient vector and Hessian matrix for each of the following functions: (a) f(x, y) = 2xy^2 + 3e^y

+   (b) f(x, y, z) = x^2 + y^2 + 2z^2 (c) f(x, y) = ln(x^2 + 2xy + 3y^2)

+   14.6 Find the minimum value of f(x, y) = (x - 3)^2 + (y - 2)^2 starting at x = 1 and y = 1, using the steepest descent method with a stopping criterion of es = 1%. Explain your results.

+   14.7 Perform one iteration of the steepest ascent method to locate the maximum of f(x, y) = 3.5x + 2y + x^2 - x^4 - 2xy - y^2 using initial guesses x = 0 and y = 0. Employ bisection to find the optimal step size in the gradient search direction.

+   14.8 Perform one iteration of the optimal gradient steepest descent method to locate the minimum of f(x, y) = -8x + x^2 + 12y + 4y^2 - 2xy using initial guesses x = 0 and y = 0.

+   14.9 Develop a program using a programming or macro language to implement the random search method. Design the subprogram so that it is expressly designed to locate a maximum. Test the program with f(x, y) from Prob. 14.7. Use a range of -2 to 2 for both x and y.