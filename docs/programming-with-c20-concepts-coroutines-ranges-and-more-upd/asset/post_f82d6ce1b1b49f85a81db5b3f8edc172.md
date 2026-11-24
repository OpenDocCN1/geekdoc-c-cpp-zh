
```cpp
template<typename T,
         typename G,
         bool InitialSuspend> // A Control the initial suspend
struct promise_type_base {
    T mValue;

    std::suspend_always yield_value(T value)
    {
        mValue = value;
        return {};
    }

    auto initial_suspend()
    {
        if constexpr (InitialSuspend) { // B Either suspend always or never
            return std::suspend_always{};
        } else {
            return std::suspend_never{};
        }
    }

    std::suspend_always final_suspend() noexcept { return {}; }
    G get_return_object() { return G(this); };
    void unhandled_exception();
    void return_void() {}
};
```

As we can see, promise_type_base uses the template-parameter InitialSuspend to switch the return-type of initial_suspend. We can now control whether the coroutine suspends directly after creation or runs until a co_yield, co_return, or co_await statement is reached. The reason for the switch is that in the case of the generator for Parse, we like the coroutine to run to the first co_yield statement, but in the case of sender where we use the range-based for loop, we like to suspend the coroutine at creation and resume it when the range-based for-loop starts.

But where is the co_await part? Remember that we had an awaitable_promise_type_base before? await_transform signaled the coroutine FSM what to do to a co_await. Until now, we haven't seen that part anymore. The reason is that we split the generator in this approach. We now have a generator that only yields values, much like the implementation in our very first example counter. DataStreamReader implements the co_await-part. Here is this implementation:

```cpp
class DataStreamReader { // Awaitable
public:
    DataStreamReader() = default;

    // Using DesDeMovA to disable copy and move operations
    DataStreamReader&
    operator=(DataStreamReader&) noexcept = delete;

    struct Awaiter { // Awaiter implementation
        Awaiter& operator=(Awaiter&) noexcept = delete;
        Awaiter(DataStreamReader& event) noexcept
        : mEvent(event)
        {
            mEvent.mAwaiter = this;
        }

        bool await_ready() const noexcept
        {
            return mEvent.mData.has_value();
        }

        void await_suspend(std::coroutine_handle<> coroHDL) noexcept
        {
            mCoroHdl = coroHDL; // Stash the handle of the awaiting coroutine.
        }

        byte await_resume() noexcept
        {
            assert(mEvent.mData.has_value());
            return *std::exchange(mEvent.mData, std::nullopt);
        }

        void resume() { mCoroHdl.resume(); }

    private:
        DataStreamReader&   mEvent;
        std::coroutine_handle<> mCoroHdl;
    };

    // E Make DataStreamReader awaitable
    auto operator co_await() noexcept { return Awaiter{*this}; }

    void set(byte b)
    {
        mData.emplace(b);
        if (mAwaiter) { mAwaiter->resume(); }
    }

private:
    friend struct Awaiter;
    Awaiter*   mAwaiter{};
    std::optional<byte> mData{};
};
```

Class DataStreamReader is the Awaitable in this implementation. That means that DataStreamReader provides the Awaiter-type. We can see in 6 that DataStreamReader is neither copy- nor movable. To save lines, I used Peter Sommerlad’s Destructor defined Deleted Move Assignment (DesDeMovA) [4] approach to get the behavior. The idea of his approach is to delete a single special member function, the move-assignment operator, and by that, all other special member functions for move and copy are implicitly deleted. Moving on, 6 shows us the implementation of Awaiter. This type is also neither copy- nor movable, and has a constructor that takes a reference to a DataStreamReader. The reason for this approach is to keep the Awaiter-type small in terms of data. The data we like to promote with co_await is stored in DataStreamReader.

Another difference is await_suspend. Here at 6, we stash the coroutine handle. Before the generator knew the handle, this time, DataStreamReader doesn't. All other parts of Awaiter are already known or nothing special.

The crucial piece is 6, the implementation of operator co_await. This makes DataStreamReader an Awaitable. Here, we see another customization point where we can control what our type show does and how. Table 2.4 shows the three different ways to create an Awaitable. What we haven't discussed is providing a global operator co_await.

# Table 2.4: co_await operator

| Keyword | Action | Type |
|---|---|---|
| `T::operator co_await()` | Class operator for T | Stateful yield |
| `operator co_await(T)` | Global operator for T | Stateless yield |
| `auto await_transform(T)` | promise_type | Yield and await |

The using code of Parse changes slightly with the new implementation approach, as Listing 2.23 shows. This time, without the byte’s definition, they remain the same as before.

```cpp
auto stream1 = sender(std::move(fakeBytes1));
DataStreamReader dr{}; // A Create a DataStreamReader Awaitable
auto p = Parse(dr); // B Create the Parse coroutine and pass the DataStreamReader
for (const auto& b : stream1) {
    dr.set(b); // C Send the new byte to the waiting DataStreamReader
    if (const auto& res = p(); res.length()) { HandleFrame(res); }
}
auto stream2 = sender(std::move(fakeBytes2)); // D Simulate a second network stream
for (const auto& b : stream2) {
    dr.set(b); // E We still use the former dr and p and feed it with new bytes
    if (const auto& res = p(); res.length()) { HandleFrame(res); }
}
```

At A, an object of the new type DataStreamReader is created and in B passed to Parse. We can see the difference in usage now at C. The bytes are now passed to the Awaitable DataStreamReader. The result, a complete frame, is still obtained by Parse, and with that, the variable p. Here, we can see the separation we created with this implementation approach. The two parts are now decoupled. We can use the same DataStreamReader and pass it to another Parse or similar coroutine.

## 2.7 Using a coroutine with custom new / delete

The coroutines we looked at and used so far worked perfectly. The compiler did allocate the memory for them, for us, and we needed to call destroy on the coroutine-handle to bring the compiler into deallocating the memory again. But what if we like more fine-control? What if we like to provide a custom new and delete because our environment does not allow dynamic allocations from a global heap? Well, thanks to the customization points, this is easy. All we need to do is to provide the desired functions for our PromiseType. No magic required. Even for a PromiseType, the compiler follows the usual rules looking up an operator new in a class before going to the global operator new. In Listing 2.24, you see an implementation of our former promise_type_base, which has the two operators.

```cpp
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
        if constexpr (InitialSuspend) {
            return std::suspend_always{};
        } else {
            return std::suspend_never();
        }
    }

    std::suspend_always final_suspend() noexcept { return {}; }
    G get_return_object() { return G(this); };
    void unhandled_exception();
    void return_void() {}

    // Custom operator new
    void* operator new(size_t size) noexcept
    {
        return Allocate(size);
    }

    // Custom operator delete
    void operator delete(void* ptr, size_t size)
    {
        Deallocate(ptr, size);
    }

    // Allow new to be noexcept
    static auto get_return_object_on_allocation_failure()
    {
        return G(nullptr);
    }
};
```

Using a coroutine with a custom new is as simple as promised. We provide operator new for our PromiseType in A, as well as an operator delete. I made the choice to mark operator new as noexcept and therefore provide get_return_object_on_allocation_failure in G as a fallback mechanism for the compiler.

Everything else remains the same. No change of the using code is required. But there is more, right? We sometimes like to provide a custom allocator that should be used. The variant we have now still uses a single allocator.
