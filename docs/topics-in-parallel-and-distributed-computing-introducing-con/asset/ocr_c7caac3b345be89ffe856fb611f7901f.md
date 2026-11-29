# Parallel computing in a Python-based computer science course

Thomas H. Cormen
Dartmouth College

Relevant core courses: This material applies to a CS1 or a CS2 course.

Relevant parallel and distributed computing topics: Shared memory; vector model; reduction; scan; segmented operations; analysis of algorithms; sorting; quicksort.

Learning outcomes:

+   1. Break a complex computation (quicksort) into individual parallel operations.
+   2. See how to perform reductions and scans in parallel.
+   3. Understand costs of parallel operations in a shared-memory environment.
+   4. Gain practice in using parallel operations.
+   5. Understand how to analyze an asymptotic running time that is the sum of two different terms, each of which may dominate.
+   6. If students are sufficiently advanced, analyze the trade-offs between sequential and parallel computing.
+   7. Learn how to write code in a parallel style using Python.
+   8. If necessary, learn about Python’s lambda construct and how to design Python functions that take a variable number of parameters. This material is not covered in this chapter; as there are many resources elsewhere for it.

Suggested student background:

+   1. basic aspects of Python programming,
+   2. how to analyze simple code using O notation,
+   3. how to understand, write, and analyze running times of recursive functions,
+   4. (recommended) Python’s lambda construct and the * operator to gather and scatter function parameters.

Context of use: This material is designed for a CS1 or CS2 course. Some of the material might be too advanced for certain CS1 courses, depending on the students. For example, at Dartmouth College, our CS1 course draws from the general student population, and not from just the technically oriented students. Several of the nontechnical students have had trouble understanding this