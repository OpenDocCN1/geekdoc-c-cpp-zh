Linear regression, and OLS in particular, make a number of assumptions about the data, variables, and estimates. If we do not satisfy the assumptions then we cannot be certain that our estimates are correct. Certain assumptions matter more than others, and so we will focus on a core set of assumptions and a couple of ancillary assumptions. In this chapter, we will discuss assumptions, how to test for violations of assumptions, and possible solutions to any violations. By the end of this chapter, you should be able to:

+   - Understand BLUE
+   - Understand the Gauss–Markov theorem
+   - Understand the consequences of violating assumptions
+   - Test for violations of assumptions
+   - Find solutions to violations

# OLS ASSUMPTIONS

# Best Linear Unbiased Estimator (BLUE)

Our main concern when running a linear regression is that our OLS estimates are BLUE, which stands for best linear unbiased estimator. This means we want estimates that minimise the error variance (best or efficient) and estimates that on average yield the true population parameter (unbiased); and we are using linear regression (so, linear). Having estimates that are BLUE is the best-case scenario for when we are using OLS.

# Gauss–Markov Theorem

We want our estimates to be BLUE, but how do we know if they are? The Gauss–Markov theorem, named after the nineteenth-century mathematicians Karl Friedrich Gauss and Andrei Markov, states that if four assumptions hold then the OLS estimates are BLUE. The conditions are:

+   1. Predictor variables must be independent of the error term.
+   2. The correct functional form, which means the conditional mean of the error term, must be 0.
+   3. Constant variance of errors (known as homoscedasticity).
+   4. No autocorrelation between errors.

In this section, we will discuss the assumptions, problems that arise from violations, tests for violations, and consider solutions. The following section implements this all in R. The first assumption is that predictor variables must be independent of the error term. When this is the case, we say that we have exogenous predictors. When this is not the case, we say we that we have endogenous predictors, or that we have an endogeneity problem. Often this assumption is violated when we have omitted-variable bias (OVB), which basically means we

See Greene (2017) for a mathematical discussion of these assumptions.