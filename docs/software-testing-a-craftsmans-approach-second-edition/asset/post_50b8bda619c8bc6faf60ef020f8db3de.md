
based testing will never recognize this region. Finally, region 7 is a curiosity: unspecified, infeasible, yet topologically possible paths. Strictly speaking, no problem occurs here because infeasible paths cannot execute. If the corresponding code is incorrectly changed because a maintenance action (maybe by a programmer who does not fully understand the code), these could become feasible paths, as in region 3.

## References

- Huang, J.C., Detection of dataflow anomaly through program instrumentation, IEEE Transactions on Software Engineering, SE-5: pp. 226–236, 1979.
- Schach, Stephen R., Software Engineering, 2nd ed., Richard D. Irwin, Inc., and Aksen Associates, Inc., 1993.
- Miller, E.F., Tutorial: Program Testing Techniques, COMPSAC '77 IEEE Computer Society, 1977.
- Miller, Edward F. Jr., Automated software testing: a technical perspective, Amer. Programmer, Vol. 4. No. 4., April 1991, pp. 38–43.
- McCabe, Thomas J., A complexity metric, IEEE Transactions on Software Engineering, SE-2, 4, December 1976, pp. 308–320.
- McCabe, Thomas J., Structural Testing: A Software Testing Methodology Using the Cyclomatic Complexity Metric, National Bureau of Standards (Now NIST), Special Publication 500-99, Washington, D.C., 1982.
- McCabe, Thomas J., Structural Testing: A Software Testing Methodology Using the Cyclomatic Complexity Metric, McCabe and Associates, Baltimore, 1987.
- Perry, William E., A Structured Approach to Systems Testing, QED Information Systems, Inc., Wellesley, MA. 1987.

## Exercises

- 1. Find the cyclomatic complexity of the graph in Figure 9.2.
- 2. Identify a set of basis paths for the graph in Figure 9.2.
- 3. Discuss McCabe's concept of "flipping" for nodes with outdegree ≥ 3.
- 4. Suppose we take Figure 9.2 as the DD-Path graph of some program. Develop sets of paths (which would be test cases) for the C₀, C₁, and C₂ metrics.
- 5. Develop multiple-condition coverage test cases for the pseudocode triangle program. (Pay attention to the dependency between statement fragments 14 and 16 with the expression (a = b) AND (b = c).)
- 6. Rewrite the program segment 14-20 such that the compound conditions are replaced by nested if-then-else statements. Compare the cyclomatic complexity of your program with that of the existing version.

14. If (a = b) AND (b = c)
15. Then Output ("Equilateral")
16. Else If (a ≠ b) AND (a ≠ c) AND (b ≠ c)
17. Then Output ("Scalene")
18. Else Output ("Isosceles")
19. EndIf
20. EndIf

- 7. Look carefully at the original statement fragments 14–20. What happens with a test case (e.g., a = 3, b = 4, c = 3) in which a = c? The condition in Line 14 uses the transitivity of equality to eliminate the a = c condition. Is this a problem?

- 8. The whiteBox.exe program at the CRC Web site (www.crcpress.com) contains Visual Basic implementations of the Triangle, NextDate, and commission problems. The output shows the DD-Path coverage of (sets of) test cases. Use it to experiment with various sets of test cases to determine DD-Path coverage of various functional techniques.

- 9. (For mathematicians only.) For a set V to be a vector space, two operations (addition and scalar multiplication) must be defined for elements in the set. In addition, the following criteria must hold for all vectors x, y, and z ∈ V, and for all scalars k, l, 0, and 1:

  - a. if x, y ∈ V, the vector x + y ∈ V.
  - b. x + y = y + x.
  - c. (x + y) + z = x + (y + z).
  - d. there is a vector 0 ∈ V such that x + 0 = x.
  - e. for any x ∈ V, there is a vector -x ∈ V such that x + (-x) = 0.
  - f. for any x ∈ V, the vector kx ∈ V.
  - g. k(x + y) = kx + ky.
  - h. (k + l)x = kx + lx.
  - i. k(lx) = (kl)x.
  - j. 1x = x.

How many of these 10 criteria hold for the “vector space” of paths in a program?

## Data Flow Testing

Data flow testing is an unfortunate term because it suggests some connection with data flow diagrams; no connection exists. Data flow testing refers to forms of structural testing that focus on the points at which variables receive values and the points at which these values are used (or referenced). We will see that data flow testing serves as a “reality check” on path testing; indeed, many of the data flow testing proponents (and researchers) see this approach as a form of path testing. We will look at two main forms of data flow testing: one provides a set of basic definitions and a unifying structure of test coverage metrics, while the other is based on a concept called a “program slice.” Both of these formalize intuitive behaviors (and analyses) of testers; and although they both start with a program graph, both move back in the direction of functional testing.

Most programs deliver functionality in terms of data. Variables that represent data somehow receive values, and these values are used to compute values for other variables. Since the early 1960s, programmers have analyzed source code in terms of the points (statements) at which variables receive values and points at which these values are used. Many times, their analyses were based on concordances that list statement numbers in which variable names occur. Concordances were popular features of second-generation language compilers (they are still popular with COBOL programmers). Early data flow analyses often centered on a set of faults that are now known as define/reference anomalies:

- A variable that is defined but never used (referenced)
- A variable that is used but never defined
- A variable that is defined twice before it is used

Each of these anomalies can be recognized from the concordance of a program. Because the concordance information is compiler generated, these anomalies can be discovered by what is known as static analysis: finding faults in source code without executing it.

### 10.1 Define/Use Testing

Much of the formalization of define/use testing was done in the early 1980s (Rapps, 1985); the definitions in this section are compatible with those in Clarke (1989), which summarizes most define/use testing theory. This body of research is very compatible with the formulation we developed in Chapters 4 and 9. It presumes a program graph in which nodes are statement fragments (a fragment may be an entire statement) and programs that follow the structured programming precepts.

The following definitions refer to a program P that has a program graph G(P) and a set of program variables V. The program graph G(P) is constructed as in Chapter 4, with statement fragments as nodes and edges that represent node sequences. G(P) has a single-entry node and a single-exit node. We also disallow edges from a node to itself. Paths, subpaths, and cycles are as they were in Chapter 4. The set of all paths in P is PATHS(P).

### Definition

Node n ∈ G(P) is a defining node of the variable v ∈ V, written as DEF(v, n), iff the value of the variable v is defined at the statement fragment corresponding to node n.

Input statements, assignment statements, loop control statements, and procedure calls are all examples of statements that are defining nodes. When the code corresponding to such statements executes, the contents of the memory location(s) associated with the variables are changed.

### Definition

Node n ∈ G(P) is a usage node of the variable v ∈ V, written as USE(v, n), iff the value of the variable v is used at the statement fragment corresponding to node n.

Output statements, assignment statements, conditional statements, loop control statements, and procedure calls are all examples of statements that are usage nodes. When the code corresponding to such statements executes, the contents of the memory location(s) associated with the variables remain unchanged.

### Definition

A usage node USE(v, n) is a predicate use (denoted as P-use) iff the statement n is a predicate statement; otherwise, USE(v, n) is a computation use, (denoted C-use).

The nodes corresponding to predicate uses always have an outdegree ≥ 2, and nodes corresponding to computation uses always have outdegree ≤ 1.

### Definition

A definition-use path with respect to a variable v (denoted du-path) is a path in PATHS(P) such that, for some v ∈ V, there are define and usage nodes DEF(v, m) and USE(v, n) such that m and n are the initial and final nodes of the path.
