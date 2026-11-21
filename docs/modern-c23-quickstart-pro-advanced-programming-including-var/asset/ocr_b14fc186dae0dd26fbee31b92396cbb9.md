```
#include

#include

// A custom coroutine return type

struct AsyncRead {

struct promise_type;

using handle_type = std::coroutine_handle;

handle_type coro_handle;

AsyncRead(handle_type h) : coro_handle(h) {}

~AsyncRead() {

if (coro_handle) coro_handle.destroy();

}

std::string get() {

return coro_handle.promise().result;

}
```