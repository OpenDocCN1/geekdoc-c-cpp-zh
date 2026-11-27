```
promise& operator=(promise&& rhs) noexcept;
```

8 Effects: Abandons any shared state (30.6.5) and then as if `promise(std::move(rhs)).swap(*this)`.
9 Returns: *this.

```
void swap(promise& other) noexcept;
```

10 Effects: Exchanges the shared state of *this and other.
11 Postconditions: *this has the shared state (if any) that other had prior to the call to swap. other has the shared state (if any) that *this had prior to the call to swap.

```
future<R> get_future();
```

12 Returns: A future<R> object with the same shared state as *this.
13 Throws: future_error if *this has no shared state or if get_future has already been called on a promise with the same shared state as *this.

+   14 Error conditions:
+   (14.1) — future_already_retrieved if get_future has already been called on a promise with the same shared state as *this.
+   (14.2) — no_state if *this has no shared state.

```
void promise::set_value(const R& r);
void promise::set_value(R&& r);
void promise<R&>::set_value(R& r);
void promise<void>::set_value();
```

15 Effects: Atomically stores the value r in the shared state and makes that state ready (30.6.5).
16 Throws:
(16.1) — future_error if its shared state already has a stored value or exception, or
(16.2) — for the first version, any exception thrown by the constructor selected to copy an object of R, or
(16.3) — for the second version, any exception thrown by the constructor selected to move an object of R.
17 Error conditions:
(17.1) — promise_already_satisfied if its shared state already has a stored value or exception.
(17.2) — no_state if *this has no shared state.

```
void set_exception(exception_ptr p);
```

18 Requires: p is not null.
19 Effects: Atomically stores the exception pointer p in the shared state and makes that state ready (30.6.5).
20 Throws: future_error if its shared state already has a stored value or exception.
21 Error conditions:
(21.1) — promise_already_satisfied if its shared state already has a stored value or exception.
(21.2) — no_state if *this has no shared state.

```
void promise::set_value_at_thread_exit(const R& r);
void promise::set_value_at_thread_exit(R&& r);
void promise<R&>::set_value_at_thread_exit(R& r);
void promise<void>::set_value_at_thread_exit();
```

22 Effects: Stores the value r in the shared state without making that state ready immediately. Schedules