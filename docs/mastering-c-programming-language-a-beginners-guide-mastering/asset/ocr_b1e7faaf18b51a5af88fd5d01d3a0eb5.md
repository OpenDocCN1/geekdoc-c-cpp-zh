+   - The coroutine state is a heap-allocated (unless the allocation is optimized out) internal object that includes.
+     - The object of the promise.
+     - The variables (all copied by value).
+     - A representation of the current suspension point, so resume knows where to go next and destroy knows what variables were in scope locally.
+     - Local variables and temporaries with a lifespan that extends beyond the current suspension point.

+   - When a coroutine starts running, it does the following things:
+     - Using the new operator allocates a coroutine state object.
+     - To the coroutine state, copy all function parameters: by-value parameters are relocated or copied, whereas by-reference parameters are kept as references (and so may become dangling if the coroutine is resumed after the lifetime of the referred object ends).
+     - If the promise type contains a function that accepts all coroutine arguments, it is invoked with post-copy coroutine arguments. The default function is used if none is specified.
+     - Calls promise to get return object() returns an object and stores it in a local variable. When the