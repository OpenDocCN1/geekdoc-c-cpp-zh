+   - A *release sequence* headed by a release operation *A* on an atomic object *M* is a maximal contiguous subsequence of side effects in the modification order of *M*, where the first operation is *A*, and every subsequent operation
+     - is performed by the same thread that performed *A*, or
+     - is an atomic read-modify-write operation.