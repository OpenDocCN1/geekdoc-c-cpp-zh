based testing will never recognize this region. Finally, region 7 is a curiosity: unspecified, infeasible, yet topologically possible paths. Strictly speaking, no problem occurs here because infeasible paths cannot execute. If the corresponding code is incorrectly changed because a maintenance action (maybe by a programmer who does not fully understand the code), these could become feasible paths, as in region 3.

# References

+   Huang, J.C., Detection of dataflow anomaly through program instrumentation, IEEE Transactions on Software Engineering, SE-5: pp. 226–236, 1979.
+   Schach, Stephen R., Software Engineering, 2nd ed., Richard D. Irwin, Inc., and Aksen Associates, Inc., 1993.
+   Miller, E.F., Tutorial: Program Testing Techniques, COMPSAC '77 IEEE Computer Society, 1977.
+   Miller, Edward F. Jr., Automated software testing: a technical perspective, Amer. Programmer, Vol. 4. No. 4., April 1991, pp. 38–43.
+   McCabe, Thomas J., A complexity metric, IEEE Transactions on Software Engineering, SE-2, 4, December 1976, pp. 308–320.
+   McCabe, Thomas J., Structural Testing: A Software Testing Methodology Using the Cyclomatic Complexity Metric, National Bureau of Standards (Now NIST), Special Publication 500-99, Washington, D.C., 1982.
+   McCabe, Thomas J., Structural Testing: A Software Testing Methodology Using the Cyclomatic Complexity Metric, McCabe and Associates, Baltimore, 1987.
+   Perry, William E., A Structured Approach to Systems Testing, QED Information Systems, Inc., Wellesley, MA. 1987.

# Exercises

+   1. Find the cyclomatic complexity of the graph in Figure 9.2.
+   2. Identify a set of basis paths for the graph in Figure 9.2.
+   3. Discuss McCabe's concept of "flipping" for nodes with outdegree ≥ 3.
+   4. Suppose we take Figure 9.2 as the DD-Path graph of some program. Develop sets of paths (which would be test cases) for the C₀, C₁, and C₂ metrics.
+   5. Develop multiple-condition coverage test cases for the pseudocode triangle program. (Pay attention to the dependency between statement fragments 14 and 16 with the expression (a = b) AND (b = c).)
+   6. Rewrite the program segment 14-20 such that the compound conditions are replaced by nested if-then-else statements. Compare the cyclomatic complexity of your program with that of the existing version.
+   14. If (a = b) AND (b = c)
+   15. Then Output ("Equilateral")
+   16. Else If (a ≠ b) AND (a ≠ c) AND (b ≠ c)
+   17. Then Output ("Scalene")
+   18. Else Output ("Isosceles")
+   19. EndIf
+   20. EndIf