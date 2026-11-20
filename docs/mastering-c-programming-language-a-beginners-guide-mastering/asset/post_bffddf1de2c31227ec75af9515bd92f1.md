
coroutine initially suspends, the outcome of that call will be returned to the caller. Exceptions are thrown up to and including this stage, returned to the caller rather than stored in the promise.

- co_awaits the outcome of promise.initial_suspend(). suspend_always for lazily-started coroutines and suspend_never for eagerly-started coroutines are the two most used Promise kinds.

- When co_await promise.initial_suspend() returns, the coroutine's body is executed.

- When a coroutine reaches a point of suspension:
  - The caller/resumer receives the previously acquired return object, which is implicitly converted to the coroutine's return type if necessary.

- The following is what a coroutine does when it reaches the co_return statement:
  - calls promise.return_void() for:-
    - co_return;
    - co_return expr if expr is of the type void.
  - dropping off a void-returning coroutine's end. The behavior is unknown if the Promise type does not have a Promise::return_void() member method.
  - or calls promise.return_value( f ) or co_return expr with a non-void type.
  - removes any variables with automatic storage lifetime in the reverse order they were created.
  - calls promise.final_suspend().
  - co_awaits the outcome of final_suspend().
  - If there is an uncaught exception at the end of the coroutine, it does the following:
    - The exception is caught, and promise is called.
    - From within the catch-block, call unhandled_exception().
    - calls promise.final_suspend() and co_awaits the result; resuming a coroutine from this point is undefined behavior.
  - When a coroutine state is destroyed, it performs the following:
    - The promise object's destructor is called.
    - Calls the function parameter copies' destructors.
    - To release the memory occupied by the coroutine state, call operator delete.
    - Returns control to the caller.

## HEAP ALLOCATION

Coroutine state is allocated on the heap using the non-array operator new.

If a class-level replacement is defined in the Promise type, it will be utilized; otherwise, the new global operator will be used.

Those arguments will be provided to operator new if the Promise type provides a placement form of operator new that accepts extra parameters, and they match an argument list where the first argument is the size requested (of type std::size_t) and the rest are the coroutine function arguments (this makes it possible to use leading-allocator-convention for coroutines).

Even if a custom allocator is used, the call to operator new can be optimized away if:

- The coroutine state's lifespan is tightly nested within the caller's lifetime.
- If the size of the coroutine frame is known at the call site, the coroutine state is embedded in the caller's stack frame (if the caller is an ordinary function) or coroutine state is embedded in the caller's stack frame.

## Promise

We can add field value_ to this type and transfer values from the coroutine to our main function because we know the coroutine state contains an instance of promise type. How do we obtain access to the promise type? This isn't too difficult in the main function. We may maintain our coroutine handle as a std::coroutine_handle<ReturnObject3::promise_type> instead of converting it to a std::coroutine_handle<>. The promise_type& that we require will be returned by the function promise() on this coroutine handle.

## How May a Coroutine Acquire Its Promise Object Within a Coroutine?

Remember how the Awaiter object in our first example saved a copy of the coroutine handle for main!? Within the coroutine, we can use a similar approach to retrieve the promise:

```
co_await on a custom awaiter, which returns the promise object.
```

We don't want our new custom awaiter to suspend the coroutine, unlike our prior type Awaiter. After all, we can't put a legitimate return value inside the promise object until we get our hands on it; thus we won't be returning anything valid from the coroutine until then.

Even though our Awaiter::await_suspend method previously void, it is now permitted to return a bool. If await_suspend returns false in that situation, the coroutine is not suspended. In other words, a coroutine isn't truly stopped until await_ready returns false, followed by await_suspend (if type bool instead of void) returning true.

As a result, we create a new awaiter type GetPromise with the property promise_type *p_. Its await_suspend function saves the address of the promise object in p_, but returns false instead of suspending the coroutine. We've only encountered co_await expressions of type void so far. We also add an await_resume method that returns p_ since we want our co_await to return the address of the promise object this time.

```cpp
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

await_suspend can return a coroutine handle in addition to void and bool, in which case the returned handle is instantly restarted. GetPromise::await_suspend might have returned the handle h instead of false to continue the coroutine immediately, but this would likely be less efficient.

## Example:

```cpp
struct ReturnObject4 {
    struct promise_type {
        unsigned value_;
    };
    ReturnObject4 get_return_object()
    {
        return ReturnObject4 {
            .a_ =
            std::coroutine_handle<promise_type>::from_promise(*this)
        };
    }

    std::suspend_never initial_suspend() { return {}; }
    std::suspend_never final_suspend() noexcept { return {}; }
    void unhandled_exception() {}
    std::coroutine_handle<promise_type> a_;
    operator std::coroutine_handle<promise_type>() const { return a_; }
};
```

```cpp
ReturnObject4 Counter4()
{
    auto pp = co_await GetPromise<ReturnObject4::promise_type>{};
    for (unsigned c = 0; ++c) {
        pp->value_ = c;
        co_await std::suspend_always{};
    }
}
```

```cpp
void main4()
{
    std::coroutine_handle<ReturnObject4::promise_type> a = counter3();
    ReturnObject4::promise_type &promise = a.promise();
    for (int c = 0; c < 4; ++c) {
        std::cout << "counter3: " << promise.value_ << std::endl;
    }
    a.destroy();
}
```

It's worth noting that our promise object copies it's value from the coroutine into promise_type::value_ before passing it to the main function. We could have made value_ an unsigned* and returned a reference to the variable I within counter3 in a somewhat confusing way. Because the coroutine's local variables are stored in the heap's coroutine state object and their memory is preserved between co_await calls until the coroutine handle is destroyed; this is something we can achieve. It would be even handier to put I within the return object; however, there is no graceful method to do so to the way return objects are built.

Using std::coroutine_traits, the compiler determines the Promise type from the coroutine's return type.

Let R and Args... indicate the return type and parameter type list of a coroutine, respectively, and ClassT and cv-qualification (if any) denote the class type to which the coroutine belongs and its cv-qualification, respectively, if it is declared as a non-static member function.

- If the coroutine is not declared as a non-static member function, use std::coroutine_traits<R, Args...>::promise_type.
- If the coroutine is declared as a non-static member function that is not rvalue-reference-qualified, use std::coroutine_traits<R, ClassT, cv-qualification, &, Args...>::promise_type.
- If the coroutine is specified as a rvalue-reference-qualified non-static member function, use std::coroutine_traits<R, ClassT, cv-qualification, &&, Args...>::promise_type.

## co_await

The unary operation co_await suspends a coroutine and hands control back to the caller. Its operand is an expression whose type either defines operator co_await or can be converted to such a type using the current coroutine's type conversion Promise::await_transform.
