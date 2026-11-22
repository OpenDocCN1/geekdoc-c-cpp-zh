Equation (3.5) can be used to determine an approximate estimate of the error, as in

\(\epsilon_s = \frac{1.5 - 1}{1.5} 100\% = 33.3\%\)

Because \(\epsilon_s\) is not less than the required value of \(\epsilon_s\), we would continue the computation by adding another term, \(x^2/2!\), and repeating the error calculations. The process is continued until \(\epsilon_a < \epsilon_s\). The entire computation can be summarized as

| Terms | Result | \(\epsilon_t\) (%) | \(\epsilon_a\) (%) |
| :--- | :--- | :--- | :--- |
| 1 | 1 | 39.3 | |
| 2 | 1.5 | 9.02 | 33.3 |
| 3 | 1.625 | 1.44 | 7.69 |
| 4 | 1.645833333 | 0.175 | 1.27 |
| 5 | 1.648437500 | 0.0172 | 0.158 |
| 6 | 1.648697917 | 0.00142 | 0.0158 |

Thus, after six terms are included, the approximate error falls below \(\epsilon_s = 0.05\%\) and the computation is terminated. However, notice that, rather than three significant figures, the result is accurate to five! This is because, for this case, both Eqs. (3.5) and (3.7) are conservative. That is, they ensure that the result is at least as good as they specify. Although, as discussed in Chap. 6, this is not always the case for Eq. (3.5), it is true most of the time.

# ## 3.3.1 Computer Algorithm for Iterative Calculations

Many of the numerical methods described in the remainder of this text involve iterative calculations of the sort illustrated in Example 3.2. These all entail solving a mathematical problem by computing successive approximations to the solution starting from an initial guess.

The computer implementation of such iterative solutions involves loops. As we saw in Sec. 2.1.1, these come in two basic flavors: count-controlled and decision loops. Most iterative algorithms use decision loops. Thus, rather than employing a prespecified number of iterations, the process typically is repeated until an approximate error estimate falls below a stopping criterion as in Example 3.2.

A pseudocode for a generic iterative calculation is presented in Fig. 3.3. The function is passed a value (`val`) along with a stopping error criterion (`es`) and a maximum allowable number of iterations (`maxit`). The value is typically either (1) an initial value or (2) the value for which the iterative calculation is to be made.

The function first initializes three variables. These include (1) a variable `iter` that keeps track of the number of iterations, (2) a variable `sol` that holds the current estimate of the solution, and (3) a variable `ea` that holds the approximate percent relative error. Note that `ea` is initially set to a value of 100 to ensure that the loop executes at least once.

These initializations are followed by the decision loop that actually implements the iterative calculation. Prior to generating a new solution, `sol` is first assigned `sold`. Then a new value of `sol` is computed and the iteration counter is incremented. If the new value of `sol` is nonzero, the percent relative error `ea` is determined. The stopping criteria