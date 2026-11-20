# # Some Supported Checks

+   - uninitialized arguments
+   - dereferencing null pointers
+   - division by zero
+   - address of stack memory that escape function
+   - undefined result of binary operator
+   - uninitialized array subscript
+   - assigning uninitialized values
+   - uninitialized branch condition
+   - blocks that capture uninitialized values
+   - uninitialized value being returned from function
+   - value-returning function that does not return value
+   - new-delete mismatch
+   - dead code (e.g., dead stores)
+   - use of unsafe functions (e.g., getpw, gets, mktemp, strcpy, strcat)
+   - use of inferior random number generating functions (e.g., drand48)
+   - some specific examples on subsequent slides