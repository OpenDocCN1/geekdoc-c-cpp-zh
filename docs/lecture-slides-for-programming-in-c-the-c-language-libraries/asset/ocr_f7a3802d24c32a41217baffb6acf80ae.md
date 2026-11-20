+   - class to convert kernel with inexact predicates into one with exact predicates
+   - declared as:
+     `template <class K> Filtered_kernel<K>`
+   - K is kernel from which to make filtered kernel
+   - predicates of K replaced by predicates using numeric type Interval_nt
+   - if interval arithmetic can yield reliable answer, result used
+   - otherwise, exception thrown and caught by class and predicate using MP_Float used
+   - for exact predicates with Simple_cartesian<double>, use:
+     `Filtered_kernel<Simple_cartesian<double>>` or equivalently `Exact_predicates_inexact_constructions_kernel`
+   - `Exact_predicates_inexact_constructions_kernel` very commonly used