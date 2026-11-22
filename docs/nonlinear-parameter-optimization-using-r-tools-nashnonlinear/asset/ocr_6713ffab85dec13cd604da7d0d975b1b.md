Today many users are uncomfortable with having to type commands and prefer to use a pointing device such as a mouse to drag icons around a screen, choose from menu items, and generally do most of their work without touching a keyboard. R has a number of tools that allow such graphical user interfaces (GUIs) to be constructed. There are many variations on the GUI theme, each with its advantages and disadvantages for particular users. I mentored Yixuan Qiu in a 2011 Google Summer of Code project called `optimgui` which demonstrated capabilities in this area. In particular, the interface allowed the objective function to be coded (we typed code into a template), data to be provided by selection, and the function executed for a set of parameters. Testing and checking were actions we wanted to make default behavior. The user could easily select an optimizer and attempt to run it to solve the problem.

As with most optimization tools, this was relatively easy to get running to a demonstration level. The unseen bulk of the iceberg is, however, the many small but critical checks for things that are not or should not be allowed, things that will make the results unsatisfactory. Thus `optimgui` is “working” but unfinished at the time of writing and is not part of the CRAN repository.

# ## References

+   - Byrd RH, Lu P, Nocedal J and Zhu CY 1995 A limited memory algorithm for bound constrained optimization. SIAM Journal on Scientific Computing 16(5), 1190–1208.
+   - Dai YH and Yuan Y 1999 A nonlinear conjugate gradient method with a strong global convergence property. SIAM Journal on Optimization 10, 177–182.
+   - Feldman SJ, Gay DM, Maimone MW and Schryer NL 1991 Availability of f2c - a fortran to c converter. SIGPLAN Fortran Forum 10(2), 14–15.
+   - Gill PE, Murray W and Wright MH 1981 Practical Optimization. Academic Press, London. Murphy L 2012 likelihood: Methods for maximum likelihood estimation. R package version 1.5.
+   - Nash JC 1979 Compact Numerical Methods for Computers: Linear Algebra and Function Minimisation. Adam Hilger, Bristol. Second Edition, 1990, Bristol: Institute of Physics Publications.
+   - Nash JC 2011a Rcgmin: Conjugate Gradient Minimization of Nonlinear Functions with Box Constraints. Nash Information Services Inc. R package version 2011-2.10.
+   - Nash JC 2011b Rvmmin: Variable Metric Nonlinear Function Minimization with Bounds Constraints. Nash Information Services Inc. R package version 2011-2.25.
+   - Nash JC and Walker-Smith M 1987 Nonlinear Parameter Estimation: An Integrated System in BASIC. Marcel Dekker, New York. See http://www.nashinfo.com/nlpe.htm for an expanded downloadable version.
+   - Nielsen HB 2000 UCMINF - an algorithm for unconstrained, nonlinear optimization. Technical report, Department of Mathematical Modelling, Technical University of Denmark. Report IMM-REP-2000-18.
+   - Nielsen HB and Mortensen SB 2012 ucminf: General-purpose unconstrained non-linear optimization. R package version 1.1-3.