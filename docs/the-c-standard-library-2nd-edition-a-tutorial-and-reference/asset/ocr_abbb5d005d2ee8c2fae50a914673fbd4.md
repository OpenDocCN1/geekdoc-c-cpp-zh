As the example demonstrates, you have to provide the following features:

+   - A type definition of the `value_type`, which is nothing but the passed template parameter type.
+   - A constructor.
+   - A template constructor, which copies the internal state while changing the type. Note that a template constructor does not suppress the implicit declaration of the copy constructor (see Section 3.2, page 36).
+   - A member `allocate()`, which provides new memory.
+   - A member `deallocate()`, which releases memory that is no longer needed.
+   - Constructors and a destructor, if necessary, to initialize, copy, and clean up the internal state.
+   - Operators `==` and `!=`.

You don't have to provide `construct()` or `destroy()`, because their default implementations usually work fine (using `placement new` to initialize the memory and calling the destructor explicitly to clean it up).

Using this base implementation, you should find it easy to implement your own allocator. You can use the core functions `allocate()` and `deallocate()` to implement your own policy of memory allocation, such as reusing memory instead of freeing it immediately, using shared memory, mapping the memory as a segment of an object-oriented database, or just debugging memory allocations. In addition, you might provide corresponding constructors and a destructor to provide and release what `allocate()` and `deallocate()` need to fulfill their task.

Note that before C++11, you had to provide a lot more members, which, however, were easy to provide. See `alloc/mallocloc3.hpp` for a corresponding complete example, which is also covered in the supplementary section about allocator details at http://www.cppstdlib.com.

# ## 19.3 Using Allocators as a Library Programmer

This section describes the use of allocators from the viewpoint of people who use allocators to implement containers and other components that are able to handle different allocators. This section is based, with permission, partly on Section 19.4 of Bjarne Stroustrup's _The C++ Programming Language_, 3rd edition (see [Stroustrup/C++]).

As an example, let's look at a naive implementation of a vector. A vector gets its allocator as a template or a constructor argument and stores it somewhere internally:

```
namespace std {
	template <typename T,
			 typename Allocator = allocator<T> >
	class vector {
		...
		private:
			Allocator alloc;      // allocator
			T*      elems;        // array of elements
			size_type numElems;   // number of elements
			size_type sizeElems;  // size of memory for the elements
		...
	}
```