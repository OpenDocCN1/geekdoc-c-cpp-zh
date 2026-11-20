+   - Consider an atomic object *M* with the modification sequence:
+     - 0, 1, 2, 3, 4, 5, 6, 7, 8.

+   - A thread could, for example, legitimately see *M* undergo any of the following sequences of updates:
+     - 0, 4, 8
+     - 8
+     - 2, 7
+     - 0, 1, 2, 5, 7, 8
+     - 0, 1, 2, 3, 4, 5, 6, 7, 8

+   - A thread would, for example, be guaranteed *never* to see *M* undergo any of the following sequences of updates, as all of these sequences are *inconsistent* with the modification order of *M*:
+     - 1, 0
+     - 1, 2, 1
+     - 42
+     - 0, 1, 2, 3, 4, 5, 6, 7, 6, 8