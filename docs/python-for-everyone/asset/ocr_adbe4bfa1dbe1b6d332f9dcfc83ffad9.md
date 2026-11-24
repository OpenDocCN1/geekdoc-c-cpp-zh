# # Contrast the efficiency of recursive and non-recursive algorithms.

+   - Occasionally, a recursive solution runs much slower than its iterative counterpart. However, in most cases, the recursive solution is only slightly slower.
+   - In many cases, a recursive solution is easier to understand and implement correctly than an iterative solution.

![](bbox=[0.08, 0.13, 0.22, 0.18])

# # Review a complex recursion example that cannot be solved with a simple loop.

+   - The permutations of a string can be obtained more naturally through recursion than with a loop.

![](bbox=[0.81, 0.24, 0.88, 0.29])

# # Use backtracking to solve problems that require trying out multiple paths.

+   - Backtracking examines partial solutions, abandoning unsuitable ones and returning to consider other candidates.

![](bbox=[0.08, 0.34, 0.22, 0.4])

# # Recognize the phenomenon of mutual recursion in an expression evaluator.

+   - In a mutual recursion, cooperating functions or methods call each other repeatedly.

# # REVIEW QUESTIONS

+   - **R11.1** Define the terms
+     a. Recursion
+     b. Iteration
+     c. Infinite recursion
+     d. Recursive helper function
+   
+   - **R11.2** Outline, but do not implement, a recursive solution for finding the smallest value in a list.
+   
+   - **R11.3** Outline, but do not implement, a recursive solution for sorting a list of numbers.
+     *Hint:* First find the smallest value in the list.
+   
+   - **R11.4** Outline, but do not implement, a recursive solution for generating all subsets of the set {1, 2, ..., n}.
+   
+   - **R11.5** Exercise P11.15 shows an iterative way of generating all permutations of the sequence (0, 1, ..., n - 1). Explain why the algorithm produces the correct result.
+   
+   - **R11.6** Write a recursive definition of x^n, where n >= 0. *Hint:* How do you compute x^n from x^(n-1)? How does the recursion terminate?
+   
+   - **R11.7** Improve upon Exercise R11.6 by computing x^n as (x^(n/2))^2 if n is even. Why is this approach significantly faster? *Hint:* Compute x^1023 and x^1024 both ways.