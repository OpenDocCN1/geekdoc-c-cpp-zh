why we have to free the memory for the coroutine-frame ourselves. The easiest way is to let generator free the coroutine-frame in its destructor, as we can see in ①. The memory resource is also the reason why generator is move-only.

We left out ② so far, the constructor of the generator, and the friend declaration. Looking closely, you will see that the constructor of generator is private. That is because generator is part of promise_type, or better promise_type_base, as you can see at ④. During the allocation of the coroutine-frame, the promise_type is created. Let’s have a look at promise_type_base.

# 2.3.4 The promise_type

The promise_type using in the generator implementation is a hook for the compiler. Once a compiler sees a promise_type in a class, it uses the using alias to look up the type behind it, checking whether this type fulfills the promise-type interface. First, here is an implementation of promise_type_base:

```
template<typename T, typename G>
struct promise_type_base {
    T mvalue; // The value yielded or returned from a coroutine
    auto yield_value(T value) // Invoked by co_yield or co_return
    { // Store the yielded value for access outside the coroutine
        mvalue = std::move(value);
    }
    return std::suspend_always(); // Suspend the coroutine here
}
G get_return_object() { return G(this); }; // Return generator
std::suspend_always initial_suspend() { return {}; }
std::suspend_always final_suspend() noexcept { return {}; }
void void_return() {}
void unhandled_exception()
{ std::terminate(); }
static auto get_return_object_on_allocation_failure()
{ return G(nullptr); }
};
```