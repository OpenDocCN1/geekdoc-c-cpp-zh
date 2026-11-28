# [M-5] trunc() — Round to integer

# Syntax

+   - real matrix trunc(real matrix R)
+   - real matrix floor(real matrix R)
+   - real matrix ceil(real matrix R)
+   - real matrix round(real matrix R)
+   - real matrix round(real matrix R, real matrix U)

# Description

These functions convert noninteger values to integers by moving toward 0, moving down, moving up, or rounding. These functions are typically used with scalar arguments, and they return a scalar in that case. When used with vectors or matrices, the operation is performed element by element.

+   - trunc(R) returns the integer part of R.
+   - floor(R) returns the largest integer i such that i <= R.
+   - ceil(R) returns the smallest integer i such that i >= R.
+   - round(R) returns the integer closest to R.
+   - round(R, U) returns the values of R rounded in units of U and is equivalent to round((R/U)):*U.
+   - For instance, round(R, 2) returns R rounded to the closest even number. round(R, .5) returns R rounded to the closest multiple of one half. round(R, 1) returns R rounded to the closest integer and so is equivalent to round(R).

# Remarks

Remarks are presented under the following headings:

+   - Relationship to Stata's functions
+   - Examples of rounding

# Relationship to Stata's functions

trunc() is equivalent to Stata's int() function.

floor(), ceil(), and round() are equivalent to Stata's functions of the same name.