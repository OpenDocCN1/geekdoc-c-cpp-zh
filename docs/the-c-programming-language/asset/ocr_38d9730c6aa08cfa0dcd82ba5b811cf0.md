# 36.4 Advice

+   1. Use character classifications rather than handcrafted checks on character ranges; §36.2.1.
+   2. If you implement string-like abstractions, use `character_traits` to implement operations on characters; §36.2.2.
+   3. A `basic_string` can be used to make strings of characters on any type; §36.3.
+   4. Use `strings` as variables and members rather than as base classes; §36.3.
+   5. Prefer `string` operations to C-style string functions; §36.3.1.
+   6. Return `strings` by value (rely on move semantics); §36.3.2.
+   7. Use `string::npos` to indicate “the rest of the `string`”; §36.3.2.
+   8. Do not pass a `nullptr` to a `string` function expecting a C-style string; §36.3.2.
+   9. A `string` can grow and shrink, as needed; §36.3.3.
+   10. Use `at()` rather than iterators or `[]` when you want range checking; §36.3.3, §36.3.6.
+   11. Use iterators and `[]` rather than `at()` when you want to optimize speed; §36.3.3, §36.3.6.
+   12. If you use `strings`, catch `length_error` and `out_of_range` somewhere; §36.3.3.
+   13. Use `c_str()` to produce a C-style string representation of a `string` (only) when you have to; §36.3.3.
+   14. `string` input is type sensitive and doesn’t overflow; §36.3.4.
+   15. Prefer a `string_stream` or a generic value extraction function (such as `to<X>`) over direct use of `str*` numeric conversion functions; §36.3.5.
+   16. Use the `find()` operations to locate values in a `string` (rather than writing an explicit loop); §36.3.7.
+   17. Directly or indirectly, use `substr()` to read substrings and `replace()` to write substrings; §36.3.8.