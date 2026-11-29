+   [1]
+   Numerical problems are often subtle. If you are not 100% certain about the mathematical aspects of a numerical problem, either take expert advice, experiment, or do both; §29.1.

+   [2]
+   Use variants of numeric types that are appropriate for their use; §40.2.

+   [3] Use numeric_limits to check that the numeric types are adequate for their use; §40.2.

+   [4] Specialize numeric_limits for a user-defined numeric type; §40.2.

+   [5] Prefer numeric_limits over limit macros; §40.2.1.

+   [6] Use std::complex for complex arithmetic; §40.4.

+   [7] Use {} initialization to protect against narrowing; §40.4.

+   [8] Use valarray for numeric computation when run-time efficiency is more important than flexibility with respect to operations and element types; §40.5.

+   [9]
+   Express operations on part of an array in terms of slices rather than loops; §40.5.5.

+   [10] Slices is a generally useful abstraction for access of compact data; §40.5.4, §40.5.6.

+   [11] Consider accumulate(), inner_product(), partial_sum(), and adjacent_difference() before you write a loop to compute a value from a sequence; §40.6.

+   [12] Bind an engine to a distribution to get a random number generator; §40.7.