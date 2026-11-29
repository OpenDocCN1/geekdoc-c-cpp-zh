![](bbox=[0.25, 0.04, 0.75, 0.24])

Figure 295.1. Number of #include preprocessor directives, that contain the quote-delimited form of header name (occurrences of the <> delimited form were not counted), having a given nesting depth. Based on the translated form of this book's benchmark programs.

# C++

The following is a non-normative specification.

Annex Bp2 Case labels for a `switch` statement (excluding those for any nested `switch` statements) [16384]

# Common Implementations

The number of `case` labels in a `switch` statement may affect the generated code. For instance, a processor instruction designed to indirectly jump based on an index into a jump table may have a 256 (bytes or addresses) limit on the size of jump table supported.

# Coding Guidelines

The number of `case` labels in a `switch` statement is an indication of the complexity of the application, or the algorithm. Splitting a `switch` statement into two or more `switch` statements solely for the purpose of reducing the number of `case` labels within an individual `switch` statement has costs and benefits. The following are some of the issues:

+   - The size of a large `switch` statement, in the visible source, can affect the ease of navigation of the function containing it.
+   - In some environments (e.g., freestanding environments) there may be resource limitations (these may occur as a result of processor architecture or internal limits of the translator used); for instance, generating to case tables when there are large ranges of unused case values may make inefficient use of storage, or mapping to if/else pairs may cause a critical section of code to execute too slowly.
+   - The code complexity is increased (e.g., a conditional test that did not previously exist needs to be introduced).
+   - There may not be semantically meaningful disjoint sets of `case` labels that can form a natural division into separate `switch` statements.

# Commentary

This limit does not include the members of structure tags, or typedef names, that have been defined elsewhere and are referenced in a structure or union definition. This limit may be reached in automatically generated code.