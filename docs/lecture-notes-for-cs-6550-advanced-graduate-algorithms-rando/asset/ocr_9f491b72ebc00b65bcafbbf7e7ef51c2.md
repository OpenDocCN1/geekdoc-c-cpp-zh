# Now: Parallel algorithm for MIS due to [Luby 85].
O(logm) rounds & Poly(n) processors
(CREW PRAM model
=concurrent read, exclusive write)

Idea: Have a current IS I.
Let G' = G \\ (I U N(I)) be the
remaining graph.
Any v in G' can be added to I.

Here's a simple MIS alg. (sequential alg.):

+   1. I = \emptyset, V' = V.
+   2. While (V' != \emptyset) Do:
+      a) Choose any v in V'.
+      b) Set I = I U {v}.
+      c) Set V' = V' \\ ({v} U N(v))
+   3. Output I.