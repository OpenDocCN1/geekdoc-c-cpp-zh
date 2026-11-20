+   - `std::max_align_t` is type having maximum alignment supported by implementation in all contexts
+   - `extended alignment` is alignment exceeding
+     `alignof(std::max_align_t)`
+   - in some contexts, may be possible to use extended alignment
+   - every alignment value must be nonnegative power of two