
for the method of false position because one of the initial guesses may stay fixed throughout the computation as the other guess converges on the root. For instance, in Example 5.6 the upper guess x_u remained at 1.3 while x_l converged on the root. For such cases, the interval does not shrink but rather approaches a constant value.

Example 5.6 suggests that Eq. (5.2) represents a very conservative error criterion. In fact, Eq. (5.2) actually constitutes an approximation of the discrepancy of the previous iteration. This is because for a case such as Example 5.6, where the method is converging quickly (for example, the error is being reduced nearly an order of magnitude per iteration), the root for the present iteration x_r^new is a much better estimate of the true value than the result of the previous iteration x_r^old. Thus, the quantity in the numerator of Eq. (5.2) actually represents the discrepancy of the previous iteration. Consequently, we are assured that satisfaction of Eq. (5.2) ensures that the root will be known with greater accuracy than the prescribed tolerance. However, as described in the next section, there are cases where false position converges slowly. For these cases, Eq. (5.2) becomes unreliable, and an alternative stopping criterion must be developed.

### 5.3.1 Pitfalls of the False-Position Method

Although the false-position method would seem to always be the bracketing method of preference, there are cases where it performs poorly. In fact, as in the following example, there are certain cases where bisection yields superior results.

### EXAMPLE 5.6 A Case Where Bisection Is Preferable to False Position

Problem Statement. Use bisection and false position to locate the root of f(x) = x^10 - 1 between x = 0 and 1.3.

Solution. Using bisection, the results can be summarized as

| Iteration | x_l | x_u | x_r | ε_a (%) | ε_t (%) |
|---|---|---|---|---|---|
| 1 | 0 | 1.3 | 0.65 | 100.0 | 35 |
| 2 | 0.65 | 1.3 | 0.975 | 33.3 | 2.5 |
| 3 | 0.975 | 1.3 | 1.1375 | 14.3 | 13.8 |
| 4 | 0.975 | 1.1375 | 1.05625 | 7.7 | 5.6 |
| 5 | 0.975 | 1.05625 | 1.015625 | 4.0 | 1.6 |

Thus, after five iterations, the true error is reduced to less than 2 percent. For false position, a very different outcome is obtained:

| Iteration | x_l | x_u | x_r | ε_a (%) | ε_t (%) |
|---|---|---|---|---|---|
| 1 | 0 | 1.3 | 0.09430 | - | 90.6 |
| 2 | 0.09430 | 1.3 | 0.18176 | 48.1 | 81.8 |
| 3 | 0.18176 | 1.3 | 0.26287 | 30.9 | 73.7 |
| 4 | 0.26287 | 1.3 | 0.33811 | 22.3 | 66.2 |
| 5 | 0.33811 | 1.3 | 0.40788 | 17.1 | 59.2 |

![](img/fc7b42e05f5134f23c6670046af93d32_157_0.png)

### FIGURE 5.14 Plot of f(x) = x^10 - 1, illustrating slow convergence of the false-position method.

After five iterations, the true error has only been reduced to about 59 percent. In addition, note that εa < εs. Thus, the approximate error is misleading. Insight into these results can be gained by examining a plot of the function. As in Fig. 5.14, the curve violates the premise upon which false position was based—that is, if f(xi) is much closer to zero than f(xu), then the root is closer to xi than to xu (recall Fig. 5.12). Because of the shape of the present function, the opposite is true.

The foregoing example illustrates that blanket generalizations regarding root-location methods are usually not proper. Although a method such as false position is often superior to bisection, there are invariably cases that violate this general conclusion. Therefore, in addition to using Eq. (5.2), the results should always be checked by substituting the root estimate into the original equation and determining whether the result is close to zero. Such a check should be incorporated into all computer programs for root location.

The example also illustrates a major weakness of the false-position method: its one-sidedness. That is, as iterations are proceeding, one of the bracketing points will tend to stay fixed. This can lead to poor convergence, particularly for functions with significant curvature. The following section provides a remedy.

### 5.3.2 Modified False Position

One way to mitigate the “one-sided” nature of false position is to have the algorithm detect when one of the bounds is stuck. If this occurs, the function value at the stagnant bound can be divided in half. This is called the modified false-position method.

The algorithm in Fig. 5.15 implements this strategy. Notice how counters are used to determine when one of the bounds stays fixed for two iterations. If this occurs, the function value at that stagnant bound is halved.

The effectiveness of this algorithm can be demonstrated by applying it to Example 5.6. If a stopping criterion of 0.01% is used, the bisection and standard false-position methods

```
FIGURE 5.15
Pseudocode for the modified false-position method.
FUNCTION ModFalsePos(xl, xu, es, imax, xr, iter, ea)
iter = 0
f1 = f(xl)
fu = f(xu)
DO
  xrold = xr
  xr = xu - fu * (xl - xu) / (f1 - fu)
  fr = f(xr)
  iter = iter + 1
  IF xr <> 0 THEN
    ea = Abs((xr - xrold) / xr) * 100
  END IF
  test = f1 * fr
  IF test < 0 THEN
    xu = xr
    fu = f(xu)
    iu = 0
    il = il + 1
    IF il >= 2 THEN f1 = f1 / 2
  ELSE IF test > 0 THEN
    xl = xr
    f1 = f(xl)
    il = 0
    iu = iu + 1
    IF iu >= 2 THEN fu = fu / 2
  ELSE
    ea = 0
  END IF
  IF ea < es OR iter >= imax THEN EXIT
END DO
ModFalsePos = xr
END ModFalsePos
```

would converge in 14 and 39 iterations, respectively. In contrast, the modified false-position method would converge in 12 iterations. Thus, for this example, it is somewhat more efficient than bisection and is vastly superior to the unmodified false-position method.

## 5.4 INCREMENTAL SEARCHES AND DETERMINING INITIAL GUESSES

Besides checking an individual answer, you must determine whether all possible roots have been located. As mentioned previously, a plot of the function is usually very useful in guiding you in this task. Another option is to incorporate an incremental search at the beginning of the computer program. This consists of starting at one end of the region of interest and then making function evaluations at small increments across the region. When the function changes sign, it is assumed that a root falls within the increment. The x values at the beginning and the end of the increment can then serve as the initial guesses for one of the bracketing techniques described in this chapter.

A potential problem with an incremental search is the choice of the increment length. If the length is too small, the search can be very time consuming. On the other hand, if the length is too great, there is a possibility that closely spaced roots might be missed (Fig. 5.16). The problem is compounded by the possible existence of multiple roots. A partial remedy for such cases is to compute the first derivative of the function f'(x) at the beginning and the end of each interval. If the derivative changes sign, it suggests that a minimum or maximum may have occurred and that the interval should be examined more closely for the existence of a possible root.

Although such modifications or the employment of a very fine increment can alleviate the problem, it should be clear that brute-force methods such as incremental search are not foolproof. You would be wise to supplement such automatic techniques with any other information that provides insight into the location of the roots. Such information can be found in plotting and in understanding the physical problem from which the equation originated.

![](img/fc7b42e05f5134f23c6670046af93d32_159_0.png)

## 5.1 Determine the real roots of f(x) = -0.6x^2 + 2.4x + 5.5:

- (a) Graphically.
- (b) Using the quadratic formula.
- (c) Using three iterations of the bisection method to determine the highest root. Employ initial guesses of x_l = 5 and x_u = 10. Compute the estimated error ε_s and the true error ε_t after each iteration.

## 5.2 Determine the real root of f(x) = 4x^3 - 6x^2 + 7x - 2.3:

- (a) Graphically.
- (b) Using bisection to locate the root. Employ initial guesses of x_l = 0 and x_u = 1 and iterate until the estimated error ε_s falls below a level of ε_s = 10%.

## 5.3 Determine the real root of f(x) = -26 + 85x - 91x^2 + 44x^3 - 8x^4 + x^5:

- (a) Graphically.
- (b) Using bisection to determine the root to ε_s = 10%. Employ initial guesses of x_l = 0.5 and x_u = 1.0.
- (c) Using the same computation as in (b) but use the false-position method and ε_s = 0.2%.

## 5.4 (a) Determine roots of f(x) = -13 - 20x + 19x^2 - 3x^3 graphically. In addition, determine the first root of the function with (b) bisection, and (c) false position. For (b) and (c) use initial guesses of x_l = -1 and x_u = 0, and a stopping criterion of 1%.

## 5.5 Locate the first nontrivial root of sin x = x^3, where x is in radians. Use a graphical technique and bisection with the initial interval from 0.5 to 1. Perform the computation until ε_s is less than ε_s = 2%. Also perform an error check by substituting your final answer into the original equation.

## 5.6 Determine the positive real root of ln (x^4) = 0.7 (a) graphically, (b) using three iterations of the bisection method, with initial guesses of x_l = 0.5 and x_u = 2, and (c) using three iterations of the false-position method, with the same initial guesses as in (b).

## 5.7 Determine the real root of f(x) = (0.8 - 0.3x)/x:

- (a) Analytically.
- (b) Graphically.
- (c) Using three iterations of the false-position method and initial guesses of 1 and 3. Compute the approximate error ε_a and the true error ε_t after each iteration. Is there a problem with the result?

## 5.8 Find the positive square root of 18 using the false-position method to within ε_s = 0.5%. Employ initial guesses of x_l = 4 and x_u = 5.

## 5.9 Find the smallest positive root of the function (x is in radians) x^2 [cos sqrt(x)] - 5 using the false-position method. To locate the region in which the root lies, first plot this function for values of x between 0 and 5. Perform the computation until ε_s falls below ε_s = 1%. Check your final answer by substituting it into the original function.

## 5.10 Find the positive real root of f(x) = x^4 - 8x^3 - 35x^2 + 450x - 1001 using the false-position method. Use initial guesses of x_l = 4.5 and x_u = 6 and performs five iterations. Compute both the true and approximate errors based on the fact that the root is 5.60979. Use a plot to explain your results and perform the computation to within ε_s = 1.0%.

## 5.11 Determine the real root of x^35 = 80: (a) analytically, and (b) with the false-position method to within ε_s = 2.5%. Use initial guesses of 2.0 and 5.0.

## 5.12 Given f(x) = -2x^6 - 1.6x^4 + 12x + 1 Use bisection to determine the maximum of this function. Employ initial guesses of x_l = 0 and x_u = 1, and perform iterations until the approximate relative error falls below 5%.

## 5.13 The velocity v of a falling parachutist is given by v = gm/c (1 - e^(-c/m)t) where g = 9.8 m/s^2. For a parachutist with a drag coefficient c = 15 kg/s, compute the mass m so that the velocity is v = 35 m/s at t = 9 s. Use the false-position method to determine m to a level of ε_s = 0.1%.

## 5.14 Use bisection to determine the drag coefficient needed so that an 80-kg parachutist has a velocity of 36 m/s after 4 s of free fall. Note: The acceleration of gravity is 9.81 m/s^2. Start with initial guesses of x_l = 0.1 and x_u = 0.2 and iterate until the approximate relative error falls below 2%.

## 5.15 A beam is loaded as shown in Fig. P5.15. Use the bisection method to solve for the position inside the beam where there is no moment.

![](img/fc7b42e05f5134f23c6670046af93d32_160_0.png)

## 5.16 Water is flowing in a trapezoidal channel at a rate of Q = 20 m^3/s. The critical depth y for such a channel must satisfy the equation 0 = 1 - Q^2 B / (g A_c^3)
