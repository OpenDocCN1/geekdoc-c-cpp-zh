```
bool valid() const noexcept;
```

Returns: true only if *this has a shared state.

```
future<R> get_future();
```

Returns: A future object that shares the same shared state as *this.

Throws: a future_error object if an error occurs.

# Error conditions:

+   future_already_retrieved if get_future has already been called on a packaged_task object with the same shared state as *this.

+   no_state if *this has no shared state.

```
void operator()(ArgTypes... args);
```

Effects: INVOKE(f, t1, t2, ..., tN, R), where f is the stored task of *this and t1, t2, ..., tN are the values in args.... If the task returns normally, the return value is stored as the asynchronous result in the shared state of *this, otherwise the exception thrown by the task is stored. The shared state of *this is made ready, and any threads blocked in a function waiting for the shared state of *this to become ready are unblocked.

Throws: a future_error exception object if there is no shared state or the stored task has already been invoked.

# Error conditions:

+   promise_already_satisfied if the stored task has already been invoked.

+   no_state if *this has no shared state.

Synchronization: a successful call to operator() synchronizes with (1.10) a call to any member function of a future or shared_future object that shares the shared state of *this. The completion of the invocation of the stored task and the storage of the result (whether normal or exceptional) into the shared state synchronizes with (1.10) the successful return from any member function that detects that the state is set to ready. [Note: operator() synchronizes and serializes with other functions through the shared state. — end note]

```
void make_ready_at_thread_exit(ArgTypes... args);
```

Effects: INVOKE(f, t1, t2, ..., tN, R), where f is the stored task and t1, t2, ..., tN are the values in args.... If the task returns normally, the return value is stored as the asynchronous result in the shared state of *this, otherwise the exception thrown by the task is stored. In either case, this shall be done without making that state ready (30.6.4) immediately. Schedules the shared state to be made ready when the current thread exits, after all objects of thread storage duration associated with the current thread have been destroyed.

Throws: future_error if an error condition occurs.

# Error conditions:

+   promise_already_satisfied if the stored task has already been invoked.

+   no_state if *this has no shared state.

```
void reset();
```