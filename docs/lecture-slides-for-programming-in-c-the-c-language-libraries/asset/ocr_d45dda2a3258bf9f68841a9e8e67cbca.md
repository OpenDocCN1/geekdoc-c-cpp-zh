+   - precondition: condition that must be true before function is called
+   - for example, precondition for function that computes square root of \(x\): \(x \ge 0\)
+   - postcondition: condition that must be true after function is called
+   - for example, postcondition for function that removes entry from table of size \(n\): new size of table \(n - 1\)
+   - whenever feasible, check for violations of preconditions and postconditions for functions
+   - if precondition or postcondition is violated, terminate program immediately in order to help in localizing bug (e.g., by calling `std::abort` or `std::terminate`)