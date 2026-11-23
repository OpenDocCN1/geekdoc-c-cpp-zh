too much from the underlying implementation details. Memory management questions will give you a chance to prove that you know what’s really going on.

# Things to Remember

+   - Know how to draw the stack and the heap; this can help you understand what’s going on.
+   - Avoid using low-level memory allocation and deallocation functions. In modern C++, there should be no calls to new, delete, new[], delete[], malloc(), free(), and so on. Instead, use smart pointers.
+   - Understand smart pointers; use std::unique_ptr by default, shared_ptr for shared ownership.
+   - Use std::make_unique() to create an std::unique_ptr.
+   - Use std::make_shared() to create an std::shared_ptr.
+   - Never use the deprecated std::auto_ptr; it has even been removed from C++17.
+   - If you do need to use low-level memory allocation functions, use new, delete, new[], and delete[] instead of malloc() and free().
+   - If you have an array of pointers to objects, you still need to allocate memory for each individual pointer and delete the memory—the array allocation syntax doesn’t take care of pointers.
+   - Be aware of the existence of memory allocation problem detectors, such as Valgrind, to expose memory problems.

# Types of Questions

Find-the-bug questions often contain memory issues, such as double deletion, new/delete/new[]/delete[] mix-up, and memory leaks. When you are tracing through code that makes heavy use of pointers and arrays, you should draw and update the state of the memory as you process each line of code.

Another good way to find out if a candidate understands memory is to ask how pointers and arrays differ. At this point, the differences may be so tacit in your mind that the question catches you off-guard for a moment. If that’s the case, skim Chapter 7 again for the discussion on pointers and arrays.

When answering questions about memory allocation, it’s always a good idea to mention the concept of smart pointers and their benefits for automatically cleaning up memory and other resources. You definitely should also mention that it’s much better to use Standard Library containers, such as std::vector, instead of C-style arrays, because the Standard Library containers handle memory management for you automatically.

# CHAPTERS 8 AND 9: GAINING PROFICIENCY WITH CLASSES AND OBJECTS, AND MASTERING CLASSES AND OBJECTS

There are no bounds to the types of questions you can be asked about classes and objects. Some interviews are syntax-fixated and might throw some complicated code at you. Others are less concerned with the implementation and more interested in your design skills.