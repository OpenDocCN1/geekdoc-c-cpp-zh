```
static auto get_return_object_on_allocation_failure()
{
    return G(nullptr);
};
};
```

We can first see at 4 that `promise_type_base` stores a value. This is the value we can yield with `co_yield` or `co_return` from the body of a coroutine to the caller. In 5, we see as part of the promise-type API the function `yield_value`. With each call to `co_yield` or `co_return`, this function `yield_value` is called with the value that was used with `co_yield` or `co_return`. In `promise_type_base`, we use this hook to store the value in `mValue`, as at this point, we are still within the coroutine and the coroutine-frame. 6 ensures that the coroutine gets suspended after we return from `yield_value`.

We can see a bunch of other promise-type API methods in Listing 2.6 on page 72. For now, the important one is `get_return_object`. Here we can see how the promise-type interacts with generator. Function `get_return_object` is called when the coroutine is created. This is what we store as `IntGenerator`. You can see `IntGenerator` as our communication channel into the coroutine FSM. The way the channel is created here is that `promise_type_base` passes its this-pointer to the constructor of generator. There is a way to obtain an `std::coroutine_handle` from a promise-type via `std::coroutine_handle<>::from_promise`, which is exactly what generator does in the constructor. As you can see with this implementation, having generator's constructor public makes no sense.

All this interaction between the different parts of a coroutine is depicted in Figure 2.2 on page 74 using the counter example as a base.

# 2.3.5 An iterator for generator

The last part that we haven't looked at so far is the implementation of `iterator`, so let's do that now.

```
namespace coro_iterator {
template<typename PT>
struct iterator {
std::coroutine_handle<PT> mCoroHdl{nullptr};
}
```