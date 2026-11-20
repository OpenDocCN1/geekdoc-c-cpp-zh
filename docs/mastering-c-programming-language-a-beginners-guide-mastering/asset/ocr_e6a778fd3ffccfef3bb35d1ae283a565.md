+   - calls promise.
+   - co_awaits the outcome of final_suspend().

+   - If there is an uncaught exception at the end of the coroutine, it does the following:
+     - The exception is caught, and promise is called.
+     - From within the catch-block, call unhandled_exception ().
+     - calls promise.
+     - final_suspend() and co_awaits the result; resuming a coroutine from this point is undefined behavior.

+   - When a coroutine state is destroyed, it performs the following:
+     - The promise object's destructor is called.
+     - Calls the function parameter copies' destructors.
+     - To release the memory occupied by the coroutine state, call operator delete.
+     - Returns control to the caller.

# HEAP ALLOCATION

Coroutine state is allocated on the heap using the non-array operator new.

If a class-level replacement is defined in the Promise type, it will be utilized; otherwise, the new global operator will be used.

Those arguments will be provided to operator new if the Promise type provides a placement form of operator new