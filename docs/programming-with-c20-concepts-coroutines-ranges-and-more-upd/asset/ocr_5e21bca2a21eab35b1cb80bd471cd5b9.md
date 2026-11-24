we can control what our type show does and how. Table 2.4 shows the three different ways to create an Awaitable. What we haven't discussed is providing a global operator co_await.

# Table 2.4: co_await operator

| Keyword | Action | Type |
|---|---|---|
| `T::operator co_await()` | Class operator for T | Stateful yield |
| `operator co_await(T)` | Global operator for T | Stateless yield |
| `auto await_transform(T)` | promise_type | Yield and await |

The using code of Parse changes slightly with the new implementation approach, as Listing 2.23 shows. This time, without the byte’s definition, they remain the same as before.

```
```cpp
auto stream1 = sender(std::move(fakeBytes1));
DataStreamReader dr{}; A Create a DataStreamReader Awaitable
auto p = Parse(dr); B Create the Parse coroutine and pass
the DataStreamReader
for(const auto& b : stream1) {
dr.set(b); C Send the new byte to the waiting DataStreamReader
if(const auto& res = p(); res.length()) { HandleFrame(res); }
}
auto stream2 = sender(std::move(fakeBytes2)); D Simulate a
second network stream
for(const auto& b : stream2) {
dr.set(b); E We still use the former dr and p and feed it with new
bytes
if(const auto& res = p(); res.length()) { HandleFrame(res); }
}
```
```