# Vector Example

+   - consider class `vec` that is one-dimensional dynamically-resizable array
+   - class templated on array element type `T`
+   - storage for element data allocated with `operator new`
+   - similar in spirit to `std::vector` but much simplified:
+       - cannot specify allocator to be used (i.e., always uses operator new and operator delete for memory allocation)
+       - does not provide iterators