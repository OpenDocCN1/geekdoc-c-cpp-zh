```
arena a1{};
arena a2{};

// A Pass the arena to sender
auto stream1 = sender(a1, std::move(fakeBytes1));

DataStreamReader dr{}; // B Create a DataStreamReader Awaitable
auto p = Parse(a2, dr); // C Create the Parse coroutine and pass
    the DataStreamReader

for(const auto& b : stream1) {
    dr.set(b); // D Send the new byte to the waiting DataStreamReader

    if(const auto& res = p(); res.length()) { HandleFrame(res); }
}

auto stream2 =
    sender(a1, std::move(fakeBytes2)); // E Simulate a second network stream

for(const auto& b : stream2) {
    dr.set(b); // F We still use the former dr and p and feed it with new bytes
    if(const auto& res = p(); res.length()) { HandleFrame(res); }
}
```

The using part changes slightly. We now need to pass an arena to sender and Parse, as you can in A and B. Aside from this, the rest of the code knows nothing about the arena and can be used as before.

# 2.9 Exceptions in coroutines

So far, we have looked at the happy path of coroutines, meaning that we ignored exceptions. However, as exceptions are one of the pillars of C++, we cannot ignore