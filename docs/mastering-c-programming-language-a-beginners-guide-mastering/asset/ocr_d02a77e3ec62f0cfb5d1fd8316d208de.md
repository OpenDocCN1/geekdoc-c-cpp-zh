sample generator below, we utilize this method. It implies that before returning the first value from our generator, we must restart the coroutine.

So, here's our general-purpose generator. A Generator<D> must be returned by a generator that produces type D. The main function checks if the Generator still has an output value and then uses operator() to get the next value.

# Example:

```
template<typename D>
struct Generator {
struct promise_type;
using handle_type =
std::coroutine_handle<promise_type>;

struct promise_type {
D value;
std::exception_ptr exception_;

Generator get_return_object() {
return
Generator(handle_type::from_
promise(*this));
}
std::suspend_always initial_
suspend() { return {}; }
std::suspend_always final_suspend()
noexcept { return {}; }
void unhandled_exception() {
exception_ = std::current_exception(); }
template<std::convertible_to<D>
From>
```