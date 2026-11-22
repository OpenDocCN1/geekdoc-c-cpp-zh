
![](img/fc7b42e05f5134f23c6670046af93d32_456_0.png)

![](img/fc7b42e05f5134f23c6670046af93d32_456_1.png)

16.33 Recent interest in competitive and recreational cycling has meant that engineers have directed their skills toward the design and testing of mountain bikes (Fig. P16.33a). Suppose that you are given the task of predicting the horizontal and vertical displacement of a bike bracketing system in response to a force. Assume the forces you must analyze can be simplified as depicted in Fig. P16.33b. You are interested in testing the response of the truss to a force exerted in any number of directions designated by the angle \(\theta\). The parameters for the problem are E = Young's modulus = 2 x 10^11 Pa, A = cross-sectional area = 0.0001 m^2, w = width = 0.44 m, l = length = 0.56 m, and h = height = 0.5 m. The displacements x and y can be solved by determining the values that yield a minimum potential energy. Determine the displacements for a force of 10,000 N and a range of \(\theta\)'s from 0° (horizontal) to 90° (vertical).

The epilogues of other parts of this book contain a discussion and a tabular summary of the trade-offs among various methods as well as important formulas and relationships. Most of the methods of this part are quite complicated and, consequently, cannot be summarized with simple formulas and tabular summaries. Therefore, we deviate somewhat here by providing the following narrative discussion of trade-offs and further references.

## PT4.4 TRADE-OFFS

Chapter 13 dealt with finding the optimum of an unconstrained function of a single variable. The golden-section search method is a bracketing method requiring that an interval containing a single optimum be known. It has the advantage that it minimizes function evaluations and always converges. Parabolic interpolation also works best when implemented as a bracketing method, although it can also be programmed as an open method. However, in such cases, it may diverge. Both the golden-section search and parabolic interpolation do not require derivative evaluations. Thus, they are both appropriate methods when the bracket can be readily defined and function evaluations are costly.

Newton's method is an open method not requiring that an optimum be bracketed. It can be implemented in a closed-form representation when first and second derivatives can be determined analytically. It can also be implemented in a fashion similar to the secant method with finite-difference representations of the derivatives. Although Newton's method converges rapidly near the optimum, it is often divergent for poor guesses. Convergence is also dependent on the nature of the function.

Finally, hybrid approaches are available that orchestrate various methods to attain both reliability and efficiency. Brent's method does this by combining the reliable golden-section search with speedy parabolic interpolation.

Chapter 14 covered two general types of methods to solve multidimensional unconstrained optimization problems. Direct methods such as random searches and univariate searches do not require the evaluation of the function's derivatives and are often inefficient. However they also provide a tool to find global rather than local optima. Pattern search methods like Powell's method can be very efficient and also do not require derivative evaluation.

Gradient methods use either first and sometimes second derivatives to find the optimum. The method of steepest ascent/descent provides a reliable but sometimes slow approach. In contrast, Newton's method often converges rapidly when in the vicinity of a root, but sometimes suffers from divergence. The Marquardt method uses the steepest descent method at the starting location far away from the optimum and switches to Newton's method near the optimum in an attempt to take advantage of the strengths of each method.

The Newton method can be computationally costly because it requires computation of both the gradient vector and the Hessian matrix. Quasi-Newton approaches attempt to circumvent these problems by using approximations to reduce the number of matrix evaluations (particularly the evaluation, storage, and inversion of the Hessian).

Research investigations continue today that explore the characteristics and respective strengths of various hybrid and tandem methods. Some examples are the Fletcher-Reeves conjugate gradient method and Davidon-Fletcher-Powell quasi-Newton methods.

Chapter 15 was devoted to constrained optimization. For linear problems, linear programming based on the simplex method provides an efficient means to obtain solutions. Approaches such as the GRG method are available to solve nonlinear constrained problems.

Software packages include a wide variety of optimization capabilities. As described in Chap. 15, Excel, MATLAB, and Mathcad all have built-in search capabilities that can be used for both one-dimensional and multidimensional problems routinely encountered in engineering and science.

## PT4.5 ADDITIONAL REFERENCES

General overviews of optimization including some algorithms can be found in Press et al. (2007) and Moler (2004). For multidimensional problems, additional information can be found in Dennis and Schnabel (1996), Fletcher (1980, 1981), Gill et al. (1981), and Luenberger (1984).

In addition, there are a number of advanced methods that are well suited for specific problem contexts. For example, genetic algorithms use strategies inspired by evolutionary biology such as inheritance, mutation, and selection. Because they do not make assumptions regarding the underlying search space, such evolutionary algorithms are often useful for large problems with many local optima. Related techniques include simulated annealing and Tabu search. Hillier and Lieberman (2005) provide overviews of these and a number of other advanced techniques.

![](img/fc7b42e05f5134f23c6670046af93d32_459_0.png)

## PT5.1 MOTIVATION

Data is often given for discrete values along a continuum. However, you may require estimates at points between the discrete values. The present part of this book describes techniques to fit curves to such data to obtain intermediate estimates. In addition, you may require a simplified version of a complicated function. One way to do this is to compute values of the function at a number of discrete values along the range of interest. Then, a simpler function may be derived to fit these values. Both of these applications are known as _curve fitting_.

There are two general approaches for curve fitting that are distinguished from each other on the basis of the amount of error associated with the data. First, where the data exhibits a significant degree of error or “noise,” the strategy is to derive a single curve that represents the general trend of the data. Because any individual data point may be incorrect, we make no attempt to intersect every point. Rather, the curve is designed to follow the pattern of the points taken as a group. One approach of this nature is called _least-squares regression_ (Fig. PT5.1a).

Second, where the data is known to be very precise, the basic approach is to fit a curve or a series of curves that pass directly through each of the points. Such data usually originates from tables. Examples are values for the density of water or for the heat capacity of gases as a function of temperature. The estimation of values between well-known discrete points is called _interpolation_ (Fig. PT5.1b and c).

### PT5.1.1 Noncomputer Methods for Curve Fitting

The simplest method for fitting a curve to data is to plot the points and then sketch a line that visually conforms to the data. Although this is a valid option when quick estimates are required, the results are dependent on the subjective viewpoint of the person sketching the curve.

For example, Fig. PT5.1 shows sketches developed from the same set of data by three engineers. The first did not attempt to connect the points, but rather, characterized the general upward trend of the data with a straight line (Fig. PT5.1a). The second engineer used straight-line segments or linear interpolation to connect the points (Fig. PT5.1b). This is a very common practice in engineering. If the values are truly close to being linear or are spaced closely, such an approximation provides estimates that are adequate for many engineering calculations. However, where the underlying relationship is highly curvilinear or the data is widely spaced, significant errors can be introduced by such linear interpolation. The third engineer used curves to try to capture the meanderings suggested by the data (Fig. PT5.1c). A fourth or fifth engineer would likely develop alternative fits. Obviously,
