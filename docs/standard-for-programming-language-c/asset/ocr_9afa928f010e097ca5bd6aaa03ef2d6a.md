that state to be made ready when the current thread exits, after all objects of thread storage duration associated with the current thread have been destroyed.

+   23 Throws:

+   (23.1) — future_error if its shared state already has a stored value or exception, or

+   (23.2) — for the first version, any exception thrown by the constructor selected to copy an object of R, or

+   (23.3) — for the second version, any exception thrown by the constructor selected to move an object of R.

+   24 Error conditions:

+   (24.1) — promise_already_satisfied if its shared state already has a stored value or exception.

+   (24.2) — no_state if *this has no shared state.

```
void set_exception_at_thread_exit(exception_ptr p);
```

+   25 Requires: p is not null.

26 Effects: Stores the exception pointer p in the shared state without making that state ready immediately. Schedules that state to be made ready when the current thread exits, after all objects of thread storage duration associated with the current thread have been destroyed.

+   27 Throws: future_error if an error condition occurs.

+   28 Error conditions:

+   (28.1) — promise_already_satisfied if its shared state already has a stored value or exception.

+   (28.2) — no_state if *this has no shared state.

```
template <class R> void swap(promise<R>& x, promise<R>& y) noexcept;
```

29 Effects: As if by x.swap(y).

# 30.6.7 Class template future

1 The class template future defines a type for asynchronous return objects which do not share their shared state with other asynchronous return objects. A default-constructed future object has no shared state. A future object with shared state can be created by functions on asynchronous providers (30.6.5) or by the move constructor and shared its shared state with the original asynchronous provider. The result (value or exception) of a future object can be set by calling a respective function on an object that shares the same shared state.

2 [Note: Member functions of future do not synchronize with themselves or with member functions of shared_future. — end note]

3 The effect of calling any member function other than the destructor, the move-assignment operator, share, or valid on a future object for which valid() == false is undefined. [Note: It is valid to move from a future object for which valid() == false. — end note ] | Implementations are encouraged to detect this case and throw an object of type future_error with an error condition of future_errc::no_state. — end note]

```
namespace std {
template <class R>
class future {
public:
future() noexcept;
future(future&&) noexcept;
future(const future& rhs) = delete;
~future();
```