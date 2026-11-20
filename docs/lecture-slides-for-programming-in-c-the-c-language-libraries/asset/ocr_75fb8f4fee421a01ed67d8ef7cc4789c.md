+   expression "new T[7]" results in one of following calls:
+   operator new[](sizeof(T) * 7 + x)
+   operator new[](sizeof(T) * 7 + x, std::align_val_t(
+   alignof(T) ))
+   where x is nonnegative implementation-dependent constant representing
+   array allocation overhead

+   expression "new (42, f) T[7]" results in one of following calls:
+   operator new[](sizeof(T) * 7 + x, 42, f)
+   operator new[](sizeof(T) * 7 + x, std::align_val_t(
+   alignof(T)), 42, f)
+   where x is nonnegative implementation-dependent constant representing
+   array allocation overhead