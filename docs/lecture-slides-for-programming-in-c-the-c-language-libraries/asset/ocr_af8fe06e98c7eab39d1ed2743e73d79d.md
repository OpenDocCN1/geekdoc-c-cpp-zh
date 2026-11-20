![](bbox=[0.06, 0.11, 0.94, 0.41])

+   each `shared_ptr<T>` object contains:
+   - pointer to object of type T (i.e., managed object or subobject thereof)
+   - pointer to control block

+   control block contains:
+   - pointer to managed object (for deletion)
+   - use count: number of `shared_ptr` instances pointing to object
+   - weak count: to be discussed later
+   - other data (i.e., deleter and allocator)

+   managed object is deleted when use count reaches zero

+   make_shared can allow memory for control block and managed object to be allocated together in single memory allocation