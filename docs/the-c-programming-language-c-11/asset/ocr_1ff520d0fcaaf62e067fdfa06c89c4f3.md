# 29.1.2 Matrix Requirements

Before proceeding with an implementation, consider what properties we might like to have:

+   - N dimensions, where N is a parameter that can vary from 0 to many, without specialized code for every dimension.
+   - N-dimensional storage is useful in general, so the element type can be anything we can store (like a vector element).
+   - The mathematical operations should apply to any type that can reasonably be described as a number, including a Matrix.
+   - Fortran-style subscripting using one index per dimension, for example, m(1,2,3) for a 3-D Matrix, yielding an element.
+   - C-style subscripting, for example, m[71], yielding a row (a row is an N-1-D sub-Matrix of an N-D Matrix).
+   - Subscripting should be potentially fast and potentially range checked.
+   - Move assignment and move constructor to ensure efficient passing of Matrix results and to eliminate expensive temporaries.
+   - Some mathematical matrix operations, such as + and ==.
+   - A way to read, write, pass around references to submatrices, Matrix_refs, for use for both reading and writing elements.
+   - The absence of resource leaks in the form of the basic guarantee (§13.2).
+   - Fused critical operations, for example, m+v*w2 as a single function call.

This is a relatively long and ambitious list, but it does not add up to “everything for everybody.” For example, I did not list:

+   - Many more mathematical matrix operations
+   - Specialized matrices (e.g., diagonal and triangular matrices)
+   - Sparse Matrix support
+   - Support for parallel execution of Matrix operations

However valuable those properties are, they go beyond what is needed to present basic programming techniques.

To provide this, I use a combination of several language features and programming techniques:

+   - Classes (of course)
+   - Parameterization with numbers and types
+   - Move constructors and assignments (to minimize copying)
+   - RAII (relying on constructors and destructors)
+   - Variadic templates (for specifying extents and for indexing)
+   - Initializer lists
+   - Operator overloading (to get conventional notation)
+   - Function objects (to carry information about subscripting)
+   - Some simple template metaprogramming (e.g., for checking initializer lists and for distinguishing reading and writing for Matrix_refs)
+   - Implementation inheritance for minimizing code replication.

Obviously, a Matrix like this could be a built-in type (as it is in many languages), but the point here is exactly that in C++ it is not built in. Instead, facilities are provided for users to make their own.