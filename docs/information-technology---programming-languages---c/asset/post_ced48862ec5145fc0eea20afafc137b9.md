
## 30.6.7 Class template shared_future [futures.shared_future]

The class template `shared_future` defines a type for asynchronous return objects which may share their shared state with other asynchronous return objects. A default-constructed `shared_future` object has no shared state. A `shared_future` object with shared state can be created by conversion from a `future` object and shares its shared state with the original asynchronous provider (30.6.4) of the shared state. The result (value or exception) of a `shared_future` object can be set by calling a respective function on an object that shares the same shared state.

[Note: Member functions of `shared_future` do not synchronize with the shared shared state. — end note]

The effect of calling any member function other than the destructor, the move-assignment operator, or `valid()` on a `shared_future` object for which `valid() == false` is undefined. [Note: Implementations are encouraged to detect this case and throw an object of type `future_error` with an error condition of `future_errc::no_state`. — end note]

```
namespace std {
template <class R>
class shared_future {
public:
  shared_future() noexcept;
  shared_future(const shared_future& rhs);
  shared_future(shared_future&& rhs) noexcept;
  shared_future(future<R>&& rhs) noexcept;
  ~shared_future();
  shared_future& operator=(const shared_future& rhs);
  shared_future& operator=(shared_future&& rhs) noexcept;
  // retrieving the value
  see below get() const;
  // functions to check state
  bool valid() const noexcept;
  void wait() const;
  template <class Rep, class Period>
  future_status wait_for(const chrono::duration<Rep, Period>& rel_time) const;
  template <class Clock, class Duration>
  future_status wait_until(const chrono::time_point<Clock, Duration>& abs_time) const;
};
```

The implementation shall provide the template `shared_future` and two specializations, `shared_future<R&>` and `shared_future<void>`. These differ only in the return type and return value of the member function `get`, as set out in its description, below.

shared_future() noexcept;
Effects: constructs an empty `shared_future` object that does not refer to a shared state.
Postcondition: `valid() == false`.

shared_future(const shared_future& rhs);
Effects: constructs a `shared_future` object that refers to the same shared state as `rhs` (if any).
Postcondition: valid() returns the same value as rhs.valid().

shared_future(future<R>&& rhs) noexcept;
shared_future(shared_future&& rhs) noexcept;
Effects: move constructs a shared_future object that refers to the shared state that was originally referred to by rhs (if any).
Postconditions:
- valid() returns the same value as rhs.valid() returned prior to the constructor invocation.
- rhs.valid() == false.

~shared_future();
Effects:
- releases any shared state (30.6.4);
- destroys *this.

shared_future& operator=(shared_future&& rhs) noexcept;
Effects:
- releases any shared state (30.6.4);
- move assigns the contents of rhs to *this.
Postconditions:
- valid() returns the same value as rhs.valid() returned prior to the assignment.
- rhs.valid() == false.

shared_future& operator=(const shared_future& rhs);
Effects:
- releases any shared state (30.6.4);
- assigns the contents of rhs to *this. [ Note: As a result, *this refers to the same shared state as rhs (if any). — end note ]
Postconditions: valid() == rhs.valid().

const R& shared_future::get() const;
R& shared_future<R&>::get() const;
void shared_future<void>::get() const;

Note: as described above, the template and its two required specializations differ only in the return type and return value of the member function get.

Note: access to a value object stored in the shared state is unsynchronized, so programmers should apply only those operations on R that do not introduce a data race (1.10).

Effects: wait(s) until the shared state is ready, then retrieves the value stored in the shared state.

Returns:
- shared_future::get() returns a const reference to the value stored in the object's shared state.

[ Note: Access through that reference after the shared state has been destroyed produces undefined behavior; this can be avoided by not storing the reference in any storage with a greater lifetime than the shared_future object that returned the reference. — end note]

- shared_future<R&>::get() returns a reference to the value stored in the object's shared state.
- shared_future<void>::get() returns nothing.

20 Throws: the stored exception, if an exception was stored in the shared state.

```
bool valid() const noexcept;
```

21 Returns: true only if *this refers to a shared state.

```
void wait() const;
```

22 Effects: blocks until the shared state is ready.

```
template <class Rep, class Period>
 future_status wait_for(const chrono::duration<Rep, Period>& rel_time) const;
```

23 Effects: none if the shared state contains a deferred function (30.6.8), otherwise blocks until the shared state is ready or until the relative timeout (30.2.4) specified by rel_time has expired.

24 Returns:
- future_status::deferred if the shared state contains a deferred function.
- future_status::ready if the shared state is ready.
- future_status::timeout if the function is returning because the relative timeout (30.2.4) specified by rel_time has expired.

```
template <class Clock, class Duration>
 future_status wait_until(const chrono::time_point<Clock, Duration>& abs_time) const;
```

25 Effects: none if the shared state contains a deferred function (30.6.8), otherwise blocks until the shared state is ready or until the absolute timeout (30.2.4) specified by abs_time has expired.

26 Returns:
- future_status::deferred if the shared state contains a deferred function.
- future_status::ready if the shared state is ready.
- future_status::timeout if the function is returning because the absolute timeout (30.2.4) specified by abs_time has expired.

## 30.6.8 Function template async [futures.async]

1 The template function async provides a mechanism to launch a function potentially in a new thread and provides the result of the function in a future object with which it shares a shared state.

```
template <class F, class... Args>
 future<typename result_of<F(Args...)>::type>
 async(F& f, Args&&... args);
 template <class F, class... Args>
 future<typename result_of<F(Args...)>::type>
 async(launch policy, F&& f, Args&&... args);
```

Requires: F and each Ti in Args shall satisfy the MoveConstructible requirements. INVOKE(DECAY_COPY(std::forward<F>(f)), DECAY_COPY(std::forward<Args>(args))...) (20.8.2, 30.3.1.2) shall be a valid expression

Effects: The first function behaves the same as a call to the second function with a policy argument of launch::async | launch::deferred and the same arguments for F and Args. The second function creates a shared state that is associated with the returned future object. The further behavior of the second function depends on the policy argument as follows (if more than one of these conditions applies, the implementation may choose any of the corresponding policies):

- if policy & launch::async is non-zero — calls INVOKE(DECAY_COPY(std::forward<F>(f)), DECAY_COPY(std::forward<Args>(args))...) (20.8.2, 30.3.1.2) as if in a new thread of execution represented by a thread object with the calls to DECAY_COPY() being evaluated in the thread that called async. Any return value is stored as the result in the shared state. Any exception propagated from the execution of INVOKE(DECAY_COPY(std::forward<F>(f)), DECAY_COPY(std::forward<Args>(args))...) is stored as the exceptional result in the shared state. The thread object is stored in the shared state and affects the behavior of any asynchronous return objects that reference that state.

- if policy & launch::deferred is non-zero — Stores DECAY_COPY(std::forward<F>(f)) and DECAY_COPY(std::forward<Args>(args))... in the shared state. These copies of f and args constitute a deferred invocation. Invocation of the deferred function evaluates INVOKE(g, xyz) where g is the stored value of DECAY_COPY(std::forward<F>(f)) and xyz is the stored copy of DECAY_COPY(std::forward<Args>(args))... . The shared state is not made ready until the function has completed. The first call to a non-timed waiting function (30.6.4) on an asynchronous return object referring to this shared state shall invoke the deferred function in the thread that called the waiting function. Once evaluation of INVOKE(g, xyz) begins, the function is no longer considered deferred. [Note: If this policy is specified together with other policies, such as when using a policy value of launch::async | launch::deferred, implementations should defer invocation or the selection of the policy when no more concurrency can be effectively exploited. — end note]

Returns: An object of type future<typename result_of<F(Args...)>::type> that refers to the shared state created by this call to async.

Synchronization: Regardless of the provided policy argument,

- the invocation of async synchronizes with (1.10) the invocation of f. [Note: This statement applies even when the corresponding future object is moved to another thread. — end note]; and

- the completion of the function f is sequenced before (1.10) the shared state is made ready. [Note: f might not be called at all, so its completion might never happen. — end note]

If the implementation chooses the launch::async policy,

- a call to a waiting function on an asynchronous return object that shares the shared state created by this async call shall block until the associated thread has completed, as if joined (30.3.1.5);

- the associated thread completion synchronizes with (1.10) the return from the first function that successfully detects the ready status of the shared state or with the return from the last function that releases the shared state, whichever happens first.

Throws: system_error if policy is launch::async and the implementation is unable to start a new thread.

Error conditions:

§ 30.6.8
