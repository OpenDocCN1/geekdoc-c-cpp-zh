each item in the structure contains not only a data portion but also a link to the next item. Algorithms must correctly account for both the data and the link.

# # Testing and Debugging Hints

+   1. A function must not return a pointer to automatic local data; otherwise, a dangling pointer will result.
+   2. If ptrA and ptrB point to the same dynamic data object, the statement delete ptrA; makes ptrB become a dangling pointer. You should now assign the value NULL to ptrB rather than leave it dangling.
+   3. Deallocate dynamic data when it is no longer needed. Memory leaks can cause you to run out of memory space.
+   4. Inaccessible objects—another cause of memory leaks—are caused by a. Shallow copying of pointers that point to dynamic data. When designing C++ classes whose data members point to dynamic data, be sure to provide a deep copy operation and a copy-constructor. b. Using the new operation when the associated variable already points to dynamic data. Before executing new, use delete to deallocate the data that is currently pointed to.
+   5. Make sure that the link member in the last node of a dynamic linked list has been set to NULL.
+   6. When visiting the components in a dynamic linked list, test for the end of the list in such a way that you don't try to dereference the NULL pointer. On many systems, dereferencing the NULL pointer will cause a run-time error.
+   7. Be sure to initialize the external pointer to each dynamic data structure.
+   8. Do not use

```
currPtr++;
```