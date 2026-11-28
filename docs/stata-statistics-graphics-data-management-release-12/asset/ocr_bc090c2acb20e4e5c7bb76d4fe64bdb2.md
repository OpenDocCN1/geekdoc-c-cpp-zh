# [M-5] moptimize() — Model optimization

# Syntax

If you are reading this entry for the first time, skip down to Description and to Remarks, and more especially, to Mathematical statement of the moptimize() problem under Remarks.

Syntax is presented under the following headings:

+   Step 1: Initialization
+   Step 2: Definition of maximization or minimization problem
+   Step 3: Perform optimization or perform a single function evaluation
+   Step 4: Post, display, or obtain results
+   Utility functions for use in all steps
+   Definition of M
+   Setting up the problem
+   Specifying dependent variables
+   Specifying independent variables
+   Specifying constraints
+   Specifying weight variables
+   Specifying survey data
+   Specifying clusters and panels
+   Specifying optimization technique
+   Specifying initial values
+   Performing one evaluation of the objective function
+   Performing optimization of the objective function
+   Tracing optimization of the objective function
+   Specifying convergence criteria
+   Accessing results
+   Storing results
+   Advanced functions
+   Syntax of evaluators
+   Syntax of type I evaluators
+   Syntax of type II evaluators
+   Syntax of type I^g evaluators
+   Syntax of type II^g evaluators
+   Syntax of type q evaluators
+   Passing extra information to evaluators
+   Utility functions

# Step 1: Initialization

```
M = moptimize_init()
```