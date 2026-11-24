At A, an object of the new type DataStreamReader is created and in B passed to Parse. We can see the difference in usage now at C. The bytes are now passed to the Awaitable DataStreamReader. The result, a complete frame, is still obtained by Parse, and with that, the variable p. Here, we can see the separation we created with this implementation approach. The two parts are now decoupled. We can use the same DataStreamReader and pass it to another Parse or similar coroutine.

# ## 2.7 Using a coroutine with custom new / delete

The coroutines we looked at and used so far worked perfectly. The compiler did allocate the memory for them, for us, and we needed to call destroy on the coroutine-handle to bring the compiler into deallocating the memory again. But what if we like more fine-control? What if we like to provide a custom new and delete because our environment does not allow dynamic allocations from a global heap? Well, thanks to the customization points, this is easy. All we need to do is to provide the desired functions for our PromiseType. No magic required. Even for a PromiseType, the compiler follows the usual rules looking up an operator new in a class before going to the global operator new. In Listing 22.24, you see an implementation of our former promise_type_base, which has the two operators.

```
template<typename T, typename G, bool InitialSuspend>
struct promise_type_base {
T mValue;

std::suspend_always yield_value(T value)
{
    mValue = value;
    return {};
}

auto initial_suspend()
{
    if constexpr(InitialSuspend) {
        return std::suspend_always{};
    } else {
```