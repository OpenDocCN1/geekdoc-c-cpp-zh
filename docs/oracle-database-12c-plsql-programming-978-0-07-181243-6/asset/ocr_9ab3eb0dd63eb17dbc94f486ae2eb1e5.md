# Subroutine Description

**Pass-by-value functions:** They receive copies of values when they are called. These functions return a single output variable upon completion. The output variable can be a scalar or compound variable. This type of function can also perform external operations, like SQL DML statements to the database.

**Pass-by-reference functions:** They receive references to variables when they are called. The references are actual parameters to the function. Like other functions, they return a single output value, which can be a scalar or compound variable. Unlike functions that work with values, this type of function can change the values of actual parameters. They return their actual parameter references upon completion to the calling program. This type of function can also perform external operations, like SQL DML statements to the database, but only in the context of a PL/SQL block.

**Pass-by-value procedures:** They receive copies of values when they are called. Procedures do not return an output variable. They only perform internal operations on local variables or external operations, like SQL statements to the database.

**Pass-by-reference procedures:** They receive references to variables when they are called. Procedures do not return an output variable. This type of procedure can change the value of actual parameters. They return their actual parameter references upon completion to the calling program. They can also perform external operations, like SQL statements to the database.

# Subroutine Illustration

![](bbox=[0.68, 0.15, 0.9, 0.65])

# TABLE 8-1. List of Subroutine Types

Subroutines are functions when they return output and are procedures when they don't. Functions return output as values represented as SQL or PL/SQL data types. Chapter 4 qualifies the characteristics of PL/SQL data types, and Appendix B discusses SQL data types. Pass-by-value functions are sometimes called expressions because you submit values that are returned as a result. When the return data type is a SQL type, you can call the function inside a SQL statement. Creating a pass-by-value function is like baking a cake. You put functions inside a black box, mix them up, and you get a result. The original ingredients or variables are consumed by making the cake. Creating a pass-by-reference function is like polishing a gem stone. You put the stone in with a solution and polish. The solution dissipates but the stone remains. The stone is your pass-by-reference or IN OUT mode variable. The remaining case is an OUT mode pass-by-reference variable. Consider the analogy of slicing up salami into pieces. Until you complete the process, you don't know how many slices it yields. The number of pieces is the OUT mode variable result.