# The std::shared_ptr Template Class (Continued)

![](bbox=[0.05, 0.13, 0.95, 0.45])

+   - each `shared_ptr<T>` object contains:
+     - pointer to object of type T (i.e., managed object or subobject thereof)
+     - pointer to control block
+   - control block contains:
+     - pointer to managed object (for deletion)
+     - use count: number of `shared_ptr` instances pointing to object
+     - weak count: to be discussed later
+     - other data (i.e., deleter and allocator)
+   - managed object is deleted when use count reaches zero