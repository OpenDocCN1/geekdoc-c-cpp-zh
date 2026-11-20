# # Data Dependencies and Vectorization

+   - vectorization changes order of computation compared to sequential case
+   - changing order of computation may yield different result
+   - cannot replace sequential loop with vectorized version if this would change result of computation
+   - need to consider independence of unrolled loop operations, which depends on vectorization factor
+   - three types of data dependencies:
+     1. flow dependency (read after write)
+     2. output dependency (write after write)
+     3. antidependency (write after read)
+   - flow and output dependencies are of most concern for vectorization