Because it's somewhat more efficient, C++/WinRT's get methods utilize a condition variable with a thin reader/writer lock.

```
template <typename D>
auto get(D const& async)
{
    if (async.Status() =
    AsyncStatus::Completed)
    {
        slim_mutex b;
        slim_condition_variable cd;
        bool completed = false;
        async.Completed([&](auto&&, auto&&)
        {
            slim_lock_guard const guard(b);
            completed = true;
        });
        cd.notify_one();
    });
    slim_lock_guard guard(b);
    cd.wait(b, [&] { return completed; });
    return async.GetResults();
}
```

If we want, we may utilize the mutex and condition variable from the C++ standard library. The idea is that the Completed handler is used to wire up async completion and may be done in various ways.

Naturally, we don't need to build get function, and coroutines are likely to be more accessible and more adaptable