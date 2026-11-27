```
future& operator=(const future& rhs) = delete;
future& operator=(future&& rhs) noexcept;
shared_future<R> share() noexcept;
// retrieving the value
see below get();
// functions to check state
bool valid() const noexcept;
void wait() const;
template <class Rep, class Period>
future_status wait_for(const chrono::duration<Rep, Period>& rel_time) const;
template <class Clock, class Duration>
future_status wait_until(const chrono::time_point<Clock, Duration>& abs_time) const;
};
```

+   4 The implementation shall provide the template future and two specializations, future<R&> and future<void>. These differ only in the return type and return value of the member function get, as set out in its description, below.

+   5 future() noexcept;

+   6 Effects: Constructs an empty future object that does not refer to a shared state.

+   7 Postconditions: valid() == false.

+   7 future(future& rhs) noexcept;

+   8 Effects: Move constructs a future object that refers to the shared state that was originally referred to by rhs (if any).

+   (8.1) — valid() returns the same value as rhs.valid() prior to the constructor invocation.

+   (8.2) — rhs.valid() == false.

+   9 ~future();

+   (9.1) — Releases any shared state (30.6.5);

+   (9.2) — destroys *this.

+   10 future& operator=(future&& rhs) noexcept;

+   (10.1) — Releases any shared state (30.6.5).

+   (10.2) — move assigns the contents of rhs to *this.

+   11 Postconditions:

+   (11.1) — valid() returns the same value as rhs.valid() prior to the assignment.

+   (11.2) — rhs.valid() == false.

+   12 shared_future<R> share() noexcept;

+   12 Returns: shared_future<R>(std::move(*this)).