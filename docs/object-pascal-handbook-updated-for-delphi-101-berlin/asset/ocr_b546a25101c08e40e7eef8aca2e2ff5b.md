+   - If there is a `var` modifier, you can change anything in the object and also replace the original object with a new one in the calling location, as happens with other `var` parameters.

# # Traditional Memory Management Tips

Memory management in Object Pascal is subject to two simple rules: You must destroy every object and memory block you create and allocate, and you must destroy each object and free each block only once. Object Pascal supports three types of memory management for dynamic elements (that is, elements not in the stack and the global memory area), detailed in this remaining part of this section:

+   - Every time you create an object, you should also free it. If you fail to do so, the memory used by that object won’t be released for other objects, until the program terminates.
+   
+   - When you create a component, you can specify an owner component, passing the owner to the component constructor. The owner component (often a form or data module) becomes responsible for destroying all the objects it owns. In other words, when you free the form, it frees all the components it owns. So, if you create a component and give it an owner, you don’t have to worry about destroying it.
+   
+   - When you allocate memory for strings, dynamic arrays, and objects referenced by interface variables (as discussed Chapter 11), Object Pascal automatically frees the memory when the reference goes out of scope. You don’t need to free a string: when it becomes unreachable, its memory is released. Something similar happens under ARC, as we’ll see later on.

# # Destroying Objects You Create

In the most simple scenario, on desktop compilers you have to create the temporary objects you destroy. Any non-temporary object should have an owner, be part of a collection, or be reclaimed though some data structure, which will become responsible for destroying it in due time.

The code used to create and destroy a temporary object is generally encapsulated in a `try`-`finally` block, so that the object is destroyed even if something goes wrong when using it: