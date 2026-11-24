them, not even in coroutines. We already saw a customization point for exceptions in the form of the PromiseType's function void unhandled_exception().

This customization point allows us to control the behavior of a coroutine in the event of an exception. There are two different stages where an exception can occur:

+   1. During the coroutines setup, i.e., when the PromiseType and Generator are created.
+   2. After the coroutine is set up and about to or already runs.

The two stages are fundamentally different. In the first stage, our PromiseType and Generator are not completely set up. An exception that occurs during that stage is directly passed to our calling code. To catch any exception, let's first add a try-catch block around the heart of our parser.

```
```cpp
try {
    auto stream1 = sender(std::move(fakeBytes1));

    DataStreamReader dr{};
    auto
    p = Parse(dr);

    for(const auto& b : stream1) {
        dr.set(b);
    }

    if(const auto& res = p(); res.length()) {
        HandleFrame(res);
    }

} catch(std::runtime_error& rt) {
    PrintException(rt);
}
```
```

As you can see, the implementation is a slightly down-stripped version. At this point, we do not care about the simulated reconnect of the stream. Other than that, all that code is now wrapped in a try-catch block, which acts on an std::runtime_error exception. This is freely chosen and the one I will throw in the following examples. Of course, other exceptions are possible as well.