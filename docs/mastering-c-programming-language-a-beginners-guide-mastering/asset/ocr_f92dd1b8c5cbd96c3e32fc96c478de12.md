automatically. All we have to do now is supply a function-like handler, which is generally a lambda:

```
```cpp
async.Completed([] (auto& async,
AsyncStatus status)
{
    // Done
});
```
```

The first parameter of the delegate will be the type of the async interface that just finished; however, completion should be treated as a simple signal. To put it another way, don't jam a lot of code inside the Completed handler. We should think of it as a noexcept handler because the async method won't know what to do if something goes wrong inside this handler. So, what are our options?

We could just use an event to inform a waiting thread.

```
```cpp
template <typename D>
auto get(D const& async)
{
    if (async.Status() !=
        AsyncStatus::Completed)
    {
        handle signal = CreateEvent(nullptr,
        true, false, nullptr);
        async.Completed([&] (auto&&, auto&&)
        {
            SetEvent(signal.get());
        });
        WaitForSingleObject(signal.get(),
        INFINITE);
    }
    return async.GetResults();
}
```
```