The calculated results are saved in an array as a solution to the problem above. So startingly, we calculate F(16) and F(17) and keep their values in an array. The F(18) is calculated by summing the values of F(17) and F(16), which are saved in an array. The computed value of F(18) is protected in an array. The value of F(19) is calculated using the sum of F(18) and F(17), and their values are stored in an array. The computed value of F(19) is stored in an array. The value of F(20) can be calculated by adding the values of F(19) and F(18), and the values of both F(19) and F(18) are saved in an array. The final computed value of F(20) is saved in an array.

How does the dynamic programming approach work? Below are the steps that the dynamic programming follows:

+   - It split the complex problem into simpler subproblems.
+   - It discovers the optimal solution to these subproblems.
+   - It stores the results of subproblems (memoization). The process of storing the results of subproblems that we get is called memorization.
+   - It reuses them so that the same subproblem is calculated more than once.
+   - Lastly, calculate the result of the complex problem.

The above five steps are the fundamental steps for dynamic programming. The dynamic programming is available for having properties such as:

Those problems that are having both overlapping subproblems and optimal substructures. Optimal substructure does mean that the solution of optimization problems