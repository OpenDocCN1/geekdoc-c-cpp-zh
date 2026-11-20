+   - overload resolution for (single-object and array) operator new performed using argument list consisting of:
+     1 amount of space requested, which has type `std::size_t`
+     2 if type has extended alignment, type's alignment, which has type `std::align_val_t`
+     3 if placement new expression, placement arguments

+   - if no matching function found, alignment removed from argument list and overload resolution performed again

+   - expression “new T” results in one of following calls:
+     `operator new(sizeof(T))`
+     `operator new(sizeof(T), std::align_val_t(alignof(T)))`

+   - expression “new (42, f) T” results in one of following calls:
+     `operator new(sizeof(T), 42, f)`
+     `operator new(sizeof(T), std::align_val_t(alignof(T),
+     42, f)`