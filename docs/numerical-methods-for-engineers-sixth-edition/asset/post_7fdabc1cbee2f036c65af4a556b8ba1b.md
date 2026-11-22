
![](img/fc7b42e05f5134f23c6670046af93d32_374_0.png)

**FIGURE 13.2** The initial step of the golden-section search algorithm involves choosing two interior points according to the golden ratio.

the maximum could be applied to discern whether the maximum occurred within the first three or the last three points.

The key to making this approach efficient is the wise choice of the intermediate points. As in bisection, the goal is to minimize function evaluations by replacing old values with new values. This goal can be achieved by specifying that the following two conditions hold (Fig. 13.2):

\(\ell_0 = \ell_1 + \ell_2\) (13.1)

\(\frac{\ell_1}{\ell_0} = \frac{\ell_2}{\ell_1}\) (13.2)

The first condition specifies that the sum of the two sublengths \(\ell_1\) and \(\ell_2\) must equal the original interval length. The second says that the ratio of the lengths must be equal. Equation (13.1) can be substituted into Eq. (13.2),

\(\frac{\ell_1}{\ell_1 + \ell_2} = \frac{\ell_2}{\ell_1}\) (13.3)

If the reciprocal is taken and \(R = \ell_2 / \ell_1\), we arrive at

\(1 + R = \frac{1}{R}\) (13.4)

or

\(R^2 + R - 1 = 0\) (13.5)

which can be solved for the positive root

\(R = \frac{-1 + \sqrt{1 - 4(-1)}}{2} = \frac{\sqrt{5} - 1}{2} = 0.61803\dots\) (13.6)

## Box 13.1 The Golden Ratio and Fibonacci Numbers

In many cultures, certain numbers are ascribed qualities. For example, we in the West are all familiar with "Lucky 7" and "Friday the 13th." Ancient Greeks called the following number the "golden ratio":

```
\frac{\sqrt{5}-1}{2} = 0.61803...
```

This ratio was employed for a number of purposes, including the development of the rectangle in Fig. 13.3. These proportions were considered aesthetically pleasing by the Greeks. Among other things, many of their temples followed this shape.

The golden ratio is related to an important mathematical series known as the Fibonacci numbers, which are

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, ...

Thus, each number after the first two represents the sum of the preceding two. This sequence pops up in many diverse areas of science and engineering. In the context of the present discussion, an interesting property of the Fibonacci sequence relates to the ratio of consecutive numbers in the sequence; that is, 1/1 = 1, 1/2 = 0.5, 2/3 = 0.667, 3/5 = 0.6, 5/8 = 0.625, 8/13 = 0.615, and so on. As one proceeds, the ratio of consecutive numbers approaches the golden ratio!

![](img/fc7b42e05f5134f23c6670046af93d32_375_0.png)

**FIGURE 13.3** The Parthenon in Athens, Greece, was constructed in the 5th century B.C. Its front dimensions can be fit almost exactly within a golden rectangle.

This value, which has been known since antiquity, is called the *golden ratio* (see Box 13.1). Because it allows optima to be found efficiently, it is the key element of the golden-section method we have been developing conceptually. Now let us derive an algorithm to implement this approach on the computer.

As mentioned above and as depicted in Fig. 13.4, the method starts with two initial guesses, \(x_l\) and \(x_u\), that bracket one local extremum of \(f(x)\). Next, two interior points \(x_1\) and \(x_2\) are chosen according to the golden ratio,

```
\(d = \frac{\sqrt{5}-1}{2}(x_u - x_l)\)
\(x_1 = x_l + d\)
\(x_2 = x_u - d\)
```

The function is evaluated at these two interior points. Two results can occur:

- 1. If, as is the case in Fig. 13.4, \(f(x_1) > f(x_2)\), then the domain of \(x\) to the left of \(x_2\), from \(x_l\) to \(x_2\), can be eliminated because it does not contain the maximum. For this case, \(x_2\) becomes the new \(x_l\) for the next round.
- 2. If \(f(x_2) > f(x_1)\), then the domain of \(x\) to the right of \(x_1\), from \(x_1\) to \(x_u\), would have been eliminated. In this case, \(x_1\) becomes the new \(x_u\) for the next round.

![](img/fc7b42e05f5134f23c6670046af93d32_376_0.png)

**FIGURE 13.4** (a) The initial step of the golden-section search algorithm involves choosing two interior points according to the golden ratio. (b) The second step involves defining a new interval that includes the optimum.

Now, here is the real benefit from the use of the golden ratio. Because the original \(x_1\) and \(x_2\) were chosen using the golden ratio, we do not have to recalculate all the function values for the next iteration. For example, for the case illustrated in Fig. 13.4, the old \(x_1\) becomes the new \(x_2\). This means that we already have the value for the new \(f(x_2)\), since it is the same as the function value at the old \(x_1\). To complete the algorithm, we now only need to determine the new \(x_1\). This is done with the same proportionality as before,

\(x_1 = x_l + \frac{\sqrt{5}-1}{2}(x_u - x_l)\)

A similar approach would be used for the alternate case where the optimum fell in the left subinterval.

As the iterations are repeated, the interval containing the extremum is reduced rapidly. In fact, each round the interval is reduced by a factor of the golden ratio (about 61.8%). That means that after 10 rounds, the interval is shrunk to about \(0.618^{10}\) or 0.008 or 0.8% of its initial length. After 20 rounds, it is about 0.0066%. This is not quite as good as the reduction achieved with bisection, but this is a harder problem.

## EXAMPLE 13.1 Golden-Section Search

Problem Statement. Use the golden-section search to find the maximum of

\( f(x) = 2 \sin x - \frac{x^2}{10} \)

within the interval \( x_l = 0 \) and \( x_u = 4 \).

Solution. First, the golden ratio is used to create the two interior points

\( d = \frac{\sqrt{5}-1}{2}(4-0) = 2.472 \)
\( x_1 = 0 + 2.472 = 2.472 \)
\( x_2 = 4 - 2.472 = 1.528 \)

The function can be evaluated at the interior points

\( f(x_2) = f(1.528) = 2 \sin(1.528) - \frac{1.528^2}{10} = 1.765 \)
\( f(x_1) = f(2.472) = 0.63 \)

Because \( f(x_2) > f(x_1) \), the maximum is in the interval defined by \( x_l \), \( x_2 \), and \( x_1 \). Thus, for the new interval, the lower bound remains \( x_l = 0 \), and \( x_1 \) becomes the upper bound, that is, \( x_u = 2.472 \). In addition, the former \( x_2 \) value becomes the new \( x_1 \), that is, \( x_1 = 1.528 \). Further, we do not have to recalculate \( f(x_1) \) because it was determined on the previous iteration as \( f(1.528) = 1.765 \).

All that remains is to compute the new values of \( d \) and \( x_2 \).

\( d = \frac{\sqrt{5}-1}{2}(2.472-0) = 1.528 \)
\( x_2 = 2.4721 - 1.528 = 0.944 \)

The function evaluation at \( x_2 \) is \( f(0.944) = 1.531 \). Since this value is less than the function value at \( x_1 \), the maximum is in the interval prescribed by \( x_2 \), \( x_1 \), and \( x_u \).

The process can be repeated, with the results tabulated below:

| i | xl | f(xl) | x2 | f(x2) | x1 | f(x1) | xu | f(xu) | d |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 1.5279 | 1.7647 | 2.4721 | 0.6300 | 4.0000 | -3.1136 | 2.4721 |
| 2 | 0 | 0 | 0.9443 | 1.5310 | 1.5279 | 1.7647 | 2.4721 | 0.6300 | 1.5279 |
| 3 | 0.9443 | 1.5310 | 1.5279 | 1.7647 | 1.8885 | 1.5432 | 2.4721 | 0.6300 | 0.9443 |
| 4 | 0.9443 | 1.5310 | 1.3050 | 1.7595 | 1.5279 | 1.7647 | 1.8885 | 1.5432 | 0.5836 |
| 5 | 1.3050 | 1.7595 | 1.5279 | 1.7647 | 1.6656 | 1.7136 | 1.8885 | 1.5432 | 0.3607 |
| 6 | 1.3050 | 1.7595 | 1.4427 | 1.7755 | 1.5279 | 1.7647 | 1.6656 | 1.7136 | 0.2229 |
| 7 | 1.3050 | 1.7595 | 1.3901 | 1.7742 | 1.4427 | 1.7755 | 1.5279 | 1.7647 | 0.1378 |
| 8 | 1.3901 | 1.7742 | 1.4427 | 1.7755 | 1.4752 | 1.7732 | 1.5279 | 1.7647 | 0.0851 |

Note that the current maximum is highlighted for every iteration. After the eighth iteration, the maximum occurs at x = 1.4427 with a function value of 1.7755. Thus, the result is converging on the true value of 1.7757 at x = 1.4276.

Recall that for bisection (Sec. 5.2.1), an exact upper bound for the error can be calculated at each iteration. Using similar reasoning, an upper bound for golden-section search can be derived as follows: Once an iteration is complete, the optimum will either fall in one of two intervals. If x2 is the optimum function value, it will be in the lower interval (xl, x2, x1). If x1 is the optimum function value, it will be in the upper interval (x2, xu, xl). Because the interior points are symmetrical, either case can be used to determine the error.

Looking at the upper interval, if the true value were at the far left, the maximum distance from the estimate would be

```
Δxa = xl - x2
= xl + R(xu - xl) - xu + R(xu - xl)
= (xl - xu) + 2R(xu - xl)
= (2R - 1)(xu - xl)
```

or 0.236(xu - xl).

If the true value were at the far right, the maximum distance from the estimate would be

```
Δxb = xu - x2
= xu - xl - R(xu - xl)
= (1 - R)(xu - xl)
```

or 0.382(xu - xl). Therefore, this case would represent the maximum error. This result can then be normalized to the optimal value for that iteration, xopt, to yield

```
εa = (1 - R) | (xu - xl) / xopt | 100%
```

This estimate provides a basis for terminating the iterations.

Pseudocode for the golden-section-search algorithm for maximization is presented in Fig. 13.5a. The minor modifications to convert the algorithm to minimization are listed in Fig. 13.5b. In both versions the x value for the optimum is returned as the function value (gold). In addition, the value of f(x) at the optimum is returned as the variable (fx).

You may be wondering why we have stressed the reduced function evaluations of the golden-section search. Of course, for solving a single optimization, the speed savings would be negligible. However, there are two important contexts where minimizing the number of function evaluations can be important. These are

- 1. Many evaluations. There are cases where the golden-section-search algorithm may be a part of a much larger calculation. In such cases, it may be called many times. Therefore, keeping function evaluations to a minimum could pay great dividends for such cases.
