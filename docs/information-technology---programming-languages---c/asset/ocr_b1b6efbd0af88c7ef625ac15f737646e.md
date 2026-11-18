promise& operator=(promise&& rhs) noexcept;

Effects: Abandons any shared state (30.6.4) and then as if `promise(std::move(rhs)).swap(*this)`.

Returns: `*this`.

void swap(promise& other) noexcept;

Effects: Exchanges the shared state of `*this` and `other`.

Postcondition: `*this` has the shared state (if any) that `other` had prior to the call to `swap`. `other` has the shared state (if any) that `*this` had prior to the call to `swap`.

future<R> get_future();

Returns: A `future<R>` object with the same shared state as `*this`.

Throws: `future_error` if `*this` has no shared state or if `get_future` has already been called on a `promise` with the same shared state as `*this`.

Error conditions:
- `future_already_retrieved` if `get_future` has already been called on a `promise` with the same shared state as `*this`.
- `no_state` if `*this` has no shared state.

void promise::set_value(const R& r);
void promise::set_value(R&& r);
void promise<R&>::set_value(R& r);
void promise<void>::set_value();

Effects: atomically stores the value `r` in the shared state and makes that state ready (30.6.4).

Throws:
- `future_error` if its shared state already has a stored value or exception, or
- for the first version, any exception thrown by the copy constructor of `R`, or
- for the second version, any exception thrown by the move constructor of `R`.

Error conditions:
- `promise_already_satisfied` if its shared state already has a stored value or exception.
- `no_state` if `*this` has no shared state.

void set_exception(exception_ptr p);

Effects: atomically stores the exception pointer `p` in the shared state and makes that state ready (30.6.4).

Throws: `future_error` if its shared state already has a stored value or exception.

Error conditions:
- `promise_already_satisfied` if its shared state already has a stored value or exception.
- `no_state` if `*this` has no shared state.

void promise::set_value_at_thread_exit(const R& r);
void promise::set_value_at_thread_exit(R&& r);
void promise<R&>::set_value_at_thread_exit(R& r);
void promise<void>::set_value_at_thread_exit();

§ 30.6.5