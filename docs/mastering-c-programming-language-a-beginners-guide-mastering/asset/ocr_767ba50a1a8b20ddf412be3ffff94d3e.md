+   - Creates a callable object that, when called, resumes execution of the coroutine at the place where the co_await statement was evaluated.

+   - Calls (or rather, jumps to) a method of co_await's target object a, sending the callable object from step 2 to that method.

The procedure in step 3 does not restore control to the coroutine when it returns. The coroutine continues to run if and when the callable from step 2 is invoked. The callable in step 2 is similar to a continuation if we've used a language that supports the call with the current continuation or if we've toyed with the Haskell Cont monad.

If a function's definition accomplishes any of the following, it's a coroutine:

+   - The co_await operator is used to pause execution until it is restarted.

# Syntax:

```
task< > tcp_echo_server() {
    char data[1045];
    while (true) {
        size_t nu = co_await socket.
            async_read_some(buffer(data));
        co_await async_write(socket,
            buffer(data, nu));
    }
}
```

+   - co_yield is a keyword that suspends execution and returns a value.