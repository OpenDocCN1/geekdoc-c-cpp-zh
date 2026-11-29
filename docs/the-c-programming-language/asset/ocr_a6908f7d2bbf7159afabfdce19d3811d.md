the return value or exception, it contains the information needed for two threads to safely exchange the information. At a minimum, a shared state must be able to hold:

+   - A value of the appropriate type or an exception. For a `future` “returning void” the value is nothing.
+   - A ready bit to indicate whether a value or exception is ready to be extracted by a `future`.
+   - The task to be executed when a `get()` is called for a `future` for a task launched by `async()` with the launch policy `deferred` (§42.4.6).
+   - A use count, so that the shared state can be destroyed when and only when its last potential user relinquishes access. In particular, if a stored value is of a class with a destructor, its destructor is called when the use count goes to zero.
+   - Some mutual exclusion data to enable unblocking of any `thread` that might be waiting (e.g., a `condition_variable`).

An implementation can take actions on a shared state:

+   - Construct: Possibly using a user-supplied allocator.
+   - Make ready: Set the “ready bit” and unblock any waiting `threads`.
+   - Release: Decrease the use count and destroy the shared state if this was the last user.
+   - Abandon: If it becomes impossible for a value or exception to be put into the shared state by a `promise` (e.g., because the `promise` is destroyed), a `future_error` exception with the error condition `broken_promise` is stored in the shared state and the shared state is made ready.

# ## 42.4.2 promise

A `promise` is the handle to a shared state (§42.4.1). It is where a task can deposit its result to be retrieved through a `future` (§42.4.4).

| `promise<T>` (§iso.30.6.5) (continues) | |
| --- | --- |
| `promise pr {};` | Default constructor: `pr` has a shared state that is not yet ready |
| `promise pr (allocator_arg_t, a);` | Construct `pr`; use allocator `a` to construct a shared state that is not yet ready |
| `promise pr (pr2);` | Move constructor: `pr` gets `pr2`'s state; `pr2` no longer has a shared state; `noexcept` |
| `pr.~promise();` | Destructor: abandon the shared state; make the result a `broken_promise` exception. |
| `pr2=move(pr)` | Move assignment: `pr2` gets `pr`'s state; `pr` no longer has a shared state; `noexcept` |
| `pr.swap(pr2)` | Exchange the values of `pr` and `pr2`; `noexcept` |
| `fu=pr.get_future()` | `fu` is the `future` corresponding to `pr` |
| `pr.set_value(x)` | The result of the task is the value `x` |
| `pr.set_value()` | Set the result of the task for a `void future` |
| `pr.set_exception(p)` | The result of the task is the exception pointed to by `p`; `p` is an `exception_ptr` |