
solutions provide the most detailed understanding of the phenomena and processes described by a differential equation; however, the classes of differential equations amenable to exact analytical solution are limited and other methods are needed outside those classes.

## NOTE 4.4: Analytical Approximations to the Solution of Differential Equations

If a differential equation in its general form has no known exact analytical solution, it may be possible to simplify some terms so that it falls into one of the classes to which analytical methods apply. This introduces a systematic error associated with the approximation(s) made or term(s) omitted, in addition to the truncation error of computation. An example is the method of parametric expansions (section 4.5) that transforms a nonlinear differential equation into a sequence of linear differential equations solvable by recurrence. The analytical approximation may also have limitations, for example the parametric solutions often can be obtained without excessive labor only for the two lowest orders. They may also raise questions of validity, such as convergence. It may happen that the approximate analytical solution of a differential equation can be obtained in finite terms using elementary functions whereas the exact analytical solution would require infinite expansions or special functions. The interpretation of the approximate analytical solution of a differential equation should take into account all the consequences of the approximation such as: (i) properties that are not generally valid but rather due to the approximation; and (ii) the possibility that other solutions are excluded by the assumptions made. The approximate analytical solution of a differential equation is an intermediate compromise between: (a) the exact analytic solution (note 4.3) that is more accurate but may be more complex or unavailable for the differential equation in question; and (b) the numerical solution of the differential equation (note 4.5) that will apply to wider classes of differential equations, and in this sense being the only alternative, while raising still more issues.

## NOTE 4.5: Numerical Solution of Differential Equations

The chief attraction of numerical methods is that they provide quantitative solutions of the widest classes of differential equations, and in many cases are the only option available. Numerical methods can be: (i) deceptively simple to apply; (ii) often much harder to justify fully than an analytic method; and (iii) almost always lead to some numbers at the end (except for overflow or underflows) whose accuracy and interpretation may be the biggest issue. The numerical methods are usually based on a discretization of a continuum into a sequence of discrete steps; this introduces a discretization error, that adds to the systematic (truncation) errors associated with approximations (computations). When applying a numerical method, ensure that: (i) the problem has a unique solution; (ii) the method converges to that solution; and (iii) the sum of discretization, systematic, and truncation errors does not call into question the accuracy of the results. It may be that the steps (i) to (iii) are harder than the application of the numerical method “ad hoc”; the latter approach may lead to overflows or underflows, numerical “instabilities”, dispersion of results, non-convergence, or simply to an apparently neat convergence that is no guarantee of correctness of the final result. If the final result is correct there may still be the question of interpretation of its meaning, that may be helped by some of the earlier approaches.

## NOTE 4.6: Complementarity of the Four Methods of Solution

The preceding account on qualitative (note 4.2) and quantitative analytical exact (note 4.3) [approximate (note 4.4)] and numerical (note 4.5) methods of solution of differential equations shows that each approach has strengths and weaknesses, and the best approach is to combine all four methods to use the strengths of some to overcome the weaknesses of the others. Starting with a differential equation describing a phenomenon or process, the qualitative theory (A) can establish: (A.1) the existence of solution; (A.2) the boundary and/or initial conditions for the unicity of solution; (A.3) the stability conditions; and (A.4) the singularities or bifurcations and associated properties. Next the differential equation is restricted to a form amenable to exact analytical solution (B): (B.1) the qualitative theory (A) indicates the general form of the solution; (B.2) the method chosen should specify the solution completely; (B.3) any issues of validity, like convergence of an infinite representation, need to be settled; and (B.4) the interpretation of the solution should lead to a good understanding of the phenomena and processes it describes.

The exact analytical solution (B) may be too restricted in its domain of application, so a more general form of the differential equation is considered, that is still amenable to approximate analytical solution (C): (C.1) the approximation(s) must be carefully chosen so as not to exclude some of the essential aspects being investigated; (C.2) once the approximation(s) is(are) made the solution should be exact, without any simplifications except those that are a consequence of previous approximations; (C.3) the results should be interpreted, bearing in mind that some properties may not be general and rather are a by-product of the approximations made at the beginning; and (C.4) it should be borne in mind that other solutions and properties may have been excluded by the approximations. The “real” problem in question, due to a complex geometry, and/or inhomogeneous media, complex forcings, etc., may not be amenable to exact (B) or approximate (C) analytical solution without excessive “idealization”, so a numerical solution (D) is sought: (D.1) the numerical method should be chosen so as to converge to the unique solution specified by the qualitative theory (A); (D.2) the presence of singularities or bifurcations may require separate treatment to avoid numerical instabilities or wrong matchings across special points; (D.3) the discretization, systematic, and truncation errors should be consistent with the required accuracy; and (D.4) the results should be interpreted with as much insight as could be gained from the preceding three approaches (A, B, C).

## NOTE 4.7: Comparison of Methods in a Sample Case

The thorough 4 x 4 = 16 step approach (note 4.6) to the solution of a differential equation is not always or often applied. In the cases of some standard differential equations, e.g., linear with constant coefficients, the general properties are already well-known; in the case of non-linear differential equations and/or variable coefficients, starting a numerical analysis while ignoring singularities and/or bifurcations could: (i) lead to instabilities or overflows, signaling that something amiss; (ii) lead smoothly to a wrong result, without any warning; or (iii) lead to the right result if the chosen method fortuitously matched the properties of the solution. Next is considered the numerical solution of a rather simple differential equation so that the exact analytical and approximate numerical approaches can be compared in detail. As a numerical method this is the simplest of samples.

## NOTE 4.8: Definition and Discretization of Derivatives of Any Order

The first-order derivative is defined as the slope (Figure 4.35a) or limit of the incremental ratio as the step size tends to zero:

```
$$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}, \quad (4.511)$$
```

if it exists. It follows that the second-order derivative (Figure 4.35b) is given by:

```
$$f''(x) = \lim_{h \to 0} \frac{f'(x+h) - f'(x)}{h} = \lim_{h \to 0} \frac{f(x+2h) - 2f(x+h) + f(x)}{h^2}. \quad (4.512a, b)$$
```

Applying the definition of derivative (4.511) iteratively it follows that the derivative of order n is given by:

```
$$f^{(n)}(x) = \lim_{h \to 0} h^{-n} \sum_{k=0}^n (-1)^{n-k} \binom{n}{k} f(x+kh). \quad (4.513)$$
```

The proof of (4.513) is made by induction: (i) it holds for n = 1 (n = 2) when it reduces to (4.511) [(4.512b)]; (ii) if it holds for n it also holds for n + 1. The proof
