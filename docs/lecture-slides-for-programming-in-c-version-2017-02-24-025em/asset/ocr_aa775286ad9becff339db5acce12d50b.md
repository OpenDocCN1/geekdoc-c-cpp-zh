+   - code:
+     ```
+     int i = 42;
+     int* p = &i;
+     assert (*p == 42);
+     ```

+   - assumptions (for some completely fictitious C++ language implementation):
+     - sizeof(int) is 4
+     - sizeof(int*) is 4
+     - &i is ((int*) 1000)
+     - &p is ((int*) 1004)

+   - memory layout:
+     | Address | | Name |
+     |---|---|---|
+     | 1000 | 42 | i |
+     | 1004 | 1000 | p |