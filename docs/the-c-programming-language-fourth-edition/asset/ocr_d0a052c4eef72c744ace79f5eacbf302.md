Does sf have a shared state? noexcept

sf.wait()

Block until a value arrives

fs=sf.wait_for(d)

Block until a value arrives or for a duration d;

fs tells if a value is ready, a timeout occurred,

ptg10564057

or execution was deferred

fs=sf.wait_until(tp)

Block until a value arrives or until a time_point tp;

fs tells if a value is ready, a timeout occurred,

or execution was deferred

Obviously, shared_future is very similar to future. The key difference is that a shared_future moves its value to a location where it can be repeatedly read and shared. As for future<T> , special rules apply for get() when a shared_future<T> ’s value type, T, is void or a reference:

+   •

shared_future<void>::get() doesn’t return a value: it just returns or throws an exception.

+   •

shared_future<T&>::get() returns a T& . A reference isn’t an object, so the library must have transmitted something else, such as a T*, and get() converts that (back) into a T& .