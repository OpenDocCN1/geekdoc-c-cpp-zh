+   - Although we only considered one specific scenario on the previous slide, the solution works in general.
+   - That is, the `wrapper` function from the previous slide will perfectly forward its single argument, regardless of what the argument happens to be (or which overload of `func` is involved).
+   - Thus, we have a general solution to the perfect-forwarding problem in the single-argument case.
+   - This solution is easily extended to an arbitrary number of arguments.