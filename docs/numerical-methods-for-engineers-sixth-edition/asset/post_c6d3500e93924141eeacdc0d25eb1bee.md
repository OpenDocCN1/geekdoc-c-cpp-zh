
We can substitute these values into Eq. (5.5) to give

n = log(4/0.0625) / log 2 = 6

Thus, if we knew beforehand that an error of less than 0.0625 was acceptable, the formula tells us that six iterations would yield the desired result.

Although we have emphasized the use of relative errors for obvious reasons, there will be cases where (usually through knowledge of the problem context) you will be able to specify an absolute error. For these cases, bisection along with Eq. (5.5) can provide a useful root-location algorithm. We will explore such applications in the end-of-chapter problems.

## 5.2.2 Bisection Algorithm

The algorithm in Fig. 5.5 can now be expanded to include the error check (Fig. 5.10). The algorithm employs user-defined functions to make root location and function evaluation more efficient. In addition, an upper limit is placed on the number of iterations. Finally, an error check is included to avoid division by zero during the error evaluation. Such would be the case when the bracketing interval is centered on zero. For this situation, Eq. (5.2) becomes infinite. If this occurs, the program skips over the error evaluation for that iteration.

The algorithm in Fig. 5.10 is not user-friendly; it is designed strictly to come up with the answer. In Prob. 5.14 at the end of this chapter, you will have the task of making it easier to use and understand.

### FIGURE 5.10 Pseudocode for function to implement bisection.

```
FUNCTION Bisect(xl, xu, es, imax, xr, iter, ea)
iter = 0
DO
xrold = xr
xr = (xl + xu) / 2
iter = iter + 1
IF xr <> 0 THEN
ea = ABS((xr - xrold) / xr) * 100
END IF
test = f(xl) * f(xr)
IF test < 0 THEN
xu = xr
ELSE IF test > 0 THEN
xl = xr
ELSE
ea = 0
END IF
IF ea < es OR iter >= imax EXIT
END DO
Bisect = xr
END Bisect
```

## 5.2.3 Minimizing Function Evaluations

The bisection algorithm in Fig. 5.10 is just fine if you are performing a single root evaluation for a function that is easy to evaluate. However, there are many instances in engineering when this is not the case. For example, suppose that you develop a computer program that must locate a root numerous times. In such cases you could call the algorithm from Fig. 5.10 thousands and even millions of times in the course of a single run.

Further, in its most general sense, a univariate function is merely an entity that returns a single value in return for a single value you send to it. Perceived in this sense, functions are not always simple formulas like the one-time equations solved in the preceding examples in this chapter. For example, a function might consist of many lines of code that could take a significant amount of execution time to evaluate. In some cases, the function might even represent an independent computer program.

Because of both these factors, it is imperative that numerical algorithms minimize function evaluations. In this light, the algorithm from Fig. 5.10 is deficient. In particular, notice that in making two function evaluations per iteration, it recalculates one of the functions that was determined on the previous iteration.

Figure 5.11 provides a modified algorithm that does not have this deficiency. We have highlighted the lines that differ from Fig. 5.10. In this case, only the new function value at

### FIGURE 5.11
Pseudocode for bisection sub-program which minimizes function evaluations.

```
FUNCTION Bisect(xl, xu, es, imax, xr, iter, ea)
    iter = 0
    fl = f(xl)
    DO
        xrold = xr
        xr = (xl + xu) / 2
        fr = f(xr)
        iter = iter + 1
        IF xr <> 0 THEN
            ea = ABS((xr - xrold) / xr) * 100
        END IF
        test = fl * fr
        IF test < 0 THEN
            xu = xr
        ELSE IF test > 0 THEN
            xl = xr
            fl = fr
        ELSE
            ea = 0
        END IF
        IF ea < es OR iter >= imax EXIT
    END DO
    Bisect = xr
END Bisect
```

the root estimate is calculated. Previously calculated values are saved and merely reassigned as the bracket shrinks. Thus, n + 1 function evaluations are performed, rather than 2n.

## 5.3 THE FALSE-POSITION METHOD

Although bisection is a perfectly valid technique for determining roots, its “brute-force” approach is relatively inefficient. False position is an alternative based on a graphical insight.

A shortcoming of the bisection method is that, in dividing the interval from xl to xu into equal halves, no account is taken of the magnitudes of f(xl) and f(xu). For example, if f(xl) is much closer to zero than f(xu), it is likely that the root is closer to xl than to xu. (Fig. 5.12). An alternative method that exploits this graphical insight is to join f(xl) and f(xu) by a straight line. The intersection of this line with the x axis represents an improved estimate of the root. The fact that the replacement of the curve by a straight line gives a “false position” of the root is the origin of the name, method of false position, or in Latin, regula falsi. It is also called the linear interpolation method.

Using similar triangles (Fig. 5.12), the intersection of the straight line with the x axis can be estimated as

\frac{f(x_l)}{x_r - x_l} = \frac{f(x_u)}{x_r - x_u} \quad (5.6)

which can be solved for (see Box 5.1 for details).

x_r = x_u - \frac{f(x_u)(x_l - x_u)}{f(x_l) - f(x_u)} \quad (5.7)

![](img/fc7b42e05f5134f23c6670046af93d32_153_0.png)

### FIGURE 5.12 A graphical depiction of the method of false position. Similar triangles used to derive the formula for the method are shaded.

### Box 5.1 Derivation of the Method of False Position

Cross-multiply Eq. (5.6) to yield

\( f(x_l)(x_r - x_u) = f(x_u)(x_r - x_l) \)

Collect terms and rearrange:

\( x_r [f(x_l) - f(x_u)] = x_u f(x_l) - x_l f(x_u) \)

Divide by \( f(x_l) - f(x_u) \):

\( x_r = \frac{x_u f(x_l) - x_l f(x_u)}{f(x_l) - f(x_u)} \) (B5.1.1)

then adding and subtracting \( x_u \) on the right-hand side:

\( x_r = x_u + \frac{x_u f(x_l)}{f(x_l) - f(x_u)} - x_u - \frac{x_l f(x_u)}{f(x_l) - f(x_u)} \)

Collecting terms yields

\( x_r = x_u + \frac{x_u f(x_l) - x_l f(x_u)}{f(x_l) - f(x_u)} \)

or

\( x_r = x_u - \frac{f(x_u)(x_l - x_u)}{f(x_l) - f(x_u)} \)

This is one form of the method of false position. Note that it allows the computation of the root \( x_r \) as a function of the lower and upper guesses \( x_l \) and \( x_u \). It can be put in an alternative form by expanding it:

\( x_r = \frac{x_u f(x_l)}{f(x_l) - f(x_u)} - \frac{x_l f(x_u)}{f(x_l) - f(x_u)} \)

which is the same as Eq. (5.7). We use this form because it involves one less function evaluation and one less multiplication than Eq. (B5.1.1). In addition, it is directly comparable with the secant method which will be discussed in Chap. 6.

This is the *false-position formula*. The value of \( x_r \) computed with Eq. (5.7) then replaces whichever of the two initial guesses, \( x_l \) or \( x_u \), yields a function value with the same sign as \( f(x_r) \). In this way, the values of \( x_l \) and \( x_u \) always bracket the true root. The process is repeated until the root is estimated adequately. The algorithm is identical to the one for bisection (Fig. 5.5) with the exception that Eq. (5.7) is used for step 2. In addition, the same stopping criterion [Eq. (5.2)] is used to terminate the computation.

### EXAMPLE 5.5 False Position

Problem Statement. Use the false-position method to determine the root of the same equation investigated in Example 5.1 [Eq. (E5.1.1)].

Solution. As in Example 5.3, initiate the computation with guesses of \( x_l = 12 \) and \( x_u = 16 \).

### First iteration:

\( x_l = 12 \quad f(x_l) = 6.0699 \)
\( x_u = 16 \quad f(x_u) = -2.2688 \)
\( x_r = 16 - \frac{-2.2688(12 - 16)}{6.0699 - (-2.2688)} = 14.9113 \)

which has a true relative error of 0.89 percent.

### Second iteration:

\( f(x_l)f(x_r) = -1.5426 \)

Therefore, the root lies in the first subinterval, and \(x_r\) becomes the upper limit for the next iteration, \(x_u = 14.9113\):

\(x_l = 12 \quad f(x_l) = 6.0699\)
\(x_u = 14.9113 \quad f(x_u) = -0.2543\)

\(x_r = 14.9113 - \frac{-0.2543(12 - 14.9113)}{2.0669 - (-0.2543)} = 14.7942\)

which has true and approximate relative errors of 0.09 and 0.79 percent. Additional iterations can be performed to refine the estimate of the roots.

A feeling for the relative efficiency of the bisection and false-position methods can be appreciated by referring to Fig. 5.13, where we have plotted the true percent relative errors for Examples 5.4 and 5.5. Note how the error for false position decreases much faster than for bisection because of the more efficient scheme for root location in the false-position method.

Recall in the bisection method that the interval between \(x_l\) and \(x_u\) grew smaller during the course of a computation. The interval, as defined as \(\Delta x/2 = |x_u - x_l|/2\) for the first iteration, therefore provided a measure of the error for this approach. This is not the case

### FIGURE 5.13 Comparison of the relative errors of the bisection and the false-position methods.

![](img/fc7b42e05f5134f23c6670046af93d32_155_0.png)
