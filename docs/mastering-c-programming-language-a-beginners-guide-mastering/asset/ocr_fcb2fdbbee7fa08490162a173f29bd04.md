that accepts extra parameters, and they match an argument list where the first argument is the size requested (of type std::size_t) and the rest are the coroutine function arguments (this makes it possible to use leading-allocator-convention for coroutines).

Even if a custom allocator is used, the call to operator new can be optimized away if:

+   - The coroutine state's lifespan is tightly nested within the caller's lifetime.
+   - If the size of the coroutine frame is known at the call site, the coroutine state is embedded in the caller's stack frame (if the caller is an ordinary function) or coroutine state is embedded in the caller's stack frame.

# Promise

We can add field value_ to this type and transfer values from the coroutine to our main function because we know the coroutine state contains an instance of promise type. How do we obtain access to the promise type? This isn't too difficult in the main function. We may maintain our coroutine handle as a std::coroutine_handle<ReturnObject3::promise_type> instead of converting it to a std::coroutine_handle<>. The promise type& that we require will be returned by the function promise() on this coroutine handle.

# How May a Coroutine Acquire Its Promise Object Within a Counter?

Remember how the Awaiter object in our first example saved a copy of the coroutine handle for main!? Within the