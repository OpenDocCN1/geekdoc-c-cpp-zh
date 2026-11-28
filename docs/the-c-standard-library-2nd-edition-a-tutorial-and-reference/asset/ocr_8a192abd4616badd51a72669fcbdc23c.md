| Operation | Effect |
| :--- | :--- |
| `promise p` | Default constructor; creates a promise with shared state |
| `promise p(allocator_arg, alloc)` | Creates a promise with `shared state`, which uses `alloc` as allocator |
| `promise p(rv)` | Move constructor; creates a new promise object, which gets the state of `rv` and removes the `shared state` from `rv` |
| `p = rv` | Move assignment; move assigns the state of `rv` to `p` and if `p` was not ready, stores a `std::future_error` exception with condition `broken_promise` there |
| `swap(p1, p2)`<br>`p1.swap(p2)` | Swaps states of `p1` and `p2` |
| `p.get_future()` | Yields a future object to retrieve the `shared state` (outcome of a thread) |
| `p.set_value(val)` | Sets `val` as (return) value and makes the state `ready` (or throws `std::future_error`) |
| `p.set_value_at_thread_exit(val)` | Sets `val` as (return) value and makes the state `ready` at the end of the current thread (or throws `std::future_error`) |
| `p.set_exception(e)` | Sets `e` as exception and makes the state `ready` (or throws `std::future_error`) |
| `p.set_exception_at_thread_exit(e)` | Sets `e` as exception and makes the state `ready` at the end of the current thread (or throws `std::future_error`) |

# Table 18.2. Operations of Objects of Class promise

Trying to call the task or `get_future()` if no state is available throws a `std::future_error` (see Section 4.3.1, page 43) with the error code `std::future_errc::no_state`. Calling `get_future()` a second time throws an exception of type `std::future_error` with the error code `std::future_errc::future_already_retrieved`. Calling the task a second time throws a `std::future_error` with the error code `std::future_errc::promise_already_satisfied`.

The destructor and `reset()` abandon the shared state, which means that the packaged task releases the `shared state` and, if the `shared state` was not ready yet, makes the state ready with a `std::future_error` with error code `std::future_errc::broken_promise` stored as outcome.

As usual, the `make_ready_at_thread_exit()` function is provided to ensure the cleanup of local objects and other stuff of a thread ending the task before the result gets processed.