# advantages of exceptions:

+   - exceptions allow for error handling code to be easily separated from code that detects error
+   - exceptions can easily pass error information many levels up call chain
+   - passing of error information up call chain managed by language (no explicit code required)

# disadvantages of exceptions:

+   - writing code that always behaves correctly in presence of exceptions requires great care (as we shall see)
+   - although possible to have no execution-time cost when exceptions not thrown, still have memory cost (to store information needed for stack unwinding for case when exception is thrown)