coroutine, we can use a similar approach to retrieve the promise:

```
co_await on a custom awaiter, which returns the promise object.
```

We don't want our new custom awaiter to suspend the coroutine, unlike our prior type Awaiter. After all, we can't put a legitimate return value inside the promise object until we get our hands on it; thus we won't be returning anything valid from the coroutine until then.

Even though our Awaiter::await_suspend method previously void, it is now permitted to return a bool. If await suspend returns are false in that situation, the coroutine is not suspended. In other words, a coroutine isn't truly stopped until await_ready returns false, followed by await_suspend (if type bool instead of void) returning true.

As a result, we create a new awaiter type GetPromise with the property promise_type *p_. Its await suspend function saves the address of the promise object in p_, but returns false instead of suspending the coroutine. We've only encountered co_await expressions of type void so far. We also add an await resume method that returns p_ since we want our co_await to return the address of the promise object this time.

```
template<typename PromiseType>
struct GetPromise {
    PromiseType *p_;
    bool await_ready() { return false; }
    bool await_suspend(std::coroutine_handle<PromiseType> a) {
        p_ = a.promise();
        return false;
    }
    PromiseType *await_resume() { return p_; }
};
```