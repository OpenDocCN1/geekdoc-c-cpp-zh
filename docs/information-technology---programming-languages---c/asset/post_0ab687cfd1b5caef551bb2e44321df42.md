

— equivalent error condition from lock.lock() or lock.unlock().

```
template <class Lock, class Clock, class Duration, class Predicate>
bool wait_until(Lock& lock, const chrono::time_point<Clock, Duration>& abs_time, Predicate pred);
```

25 Effects:

```
while (!pred())
  if (wait_until(lock, abs_time) == cv_status::timeout)
    return pred();
  return true;
```

26 Returns: pred()

27 [Note: The returned value indicates whether the predicate evaluates to true regardless of whether the timeout was triggered. — end note]

```
template <class Lock, class Rep, class Period, class Predicate>
bool wait_for(Lock& lock, const chrono::duration<Rep, Period>& rel_time, Predicate pred);
```

28 Effects: as if
 return wait_until(lock, chrono::steady_clock::now() + rel_time, std::move(pred));

29 [Note: There is no blocking if pred() is initially true, even if the timeout has already expired. — end note]

30 Postcondition: lock is locked by the calling thread.

31 Returns: pred()

32 [Note: The returned value indicates whether the predicate evaluates to true regardless of whether the timeout was triggered. — end note]

33 Throws: system_error when an exception is required (30.2.2).

34 Error conditions:

- equivalent error condition from lock.lock() or lock.unlock().

## 30.6 Futures

### 30.6.1 Overview

1 30.6 describes components that a C++ program can use to retrieve in one thread the result (value or exception) from a function that has run in the same thread or another thread. [Note: These components are not restricted to multi-threaded programs but can be useful in single-threaded programs as well. — end note]

### Header <future> synopsis

```
namespace std {
 enum class future_errc {
   broken_promise,
   future_already_retrieved,
   promise_already_satisfied,
   no_state
 };
};
```

§ 30.6.1

```
enum class launch : unspecified {
async = unspecified,
deferred = unspecified,
implementation-defined
};

enum class future_status {
ready,
timeout,
deferred
};

template <class R> struct is_error_code_enum<future_errc> : public true_type { };
error_code make_error_code(future_errc e) noexcept;
error_condition make_error_condition(future_errc e) noexcept;

const error_category& future_category() noexcept;

class future_error;

template <class R> class promise;
template <class R> class promise<R&>;
template <> class promise<void>;

template <class R>
void swap(promise<R&> x, promise<R&> y) noexcept;

template <class R, class Alloc>
struct uses_allocator<promise<R>, Alloc>;

template <class R> class future;
template <class R> class future<R&>;
template <> class future<void>;

template <class R> class shared_future;
template <class R> class shared_future<R&>;
template <> class shared_future<void>;

template <class> class packaged_task; // undefined
template <class R, class... ArgTypes>
class packaged_task<R(ArgTypes...)>;
void swap(packaged_task<R(ArgTypes...)>&, packaged_task<R(ArgTypes...)>&) noexcept;

template <class R, class Alloc>
struct uses_allocator<packaged_task<R>, Alloc>;

template <class F, class... ArgTypes>
future<typename result_of<F(ArgTypes...)>::type>
async(F&& f, ArgTypes&&... args);
template <class F, class... Args>
future<typename result_of<F(Args...)>::type>
async(launch policy, F&& f, Args&&... args);
}

§ 30.6.1
```

2 The enum type launch is an implementation-defined bitmask type (17.5.2.1.3) with launch::async and launch::deferred denoting individual bits. [Note: Implementations can provide bitmasks to specify restrictions on task interaction by functions launched by async() applicable to a corresponding subset of available launch policies. Implementations can extend the behavior of the first overload of async() by adding their extensions to the launch policy under the “as if” rule. — end note]

### 30.6.2 Error handling [futures.errors]

```
const error_category& future_category() noexcept;
```

1 Returns: A reference to an object of a type derived from class error_category.

2 The object's default_error_condition and equivalent virtual functions shall behave as specified for the class error_category. The object's name virtual function shall return a pointer to the string "future".

```
error_code make_error_code(future_errc e) noexcept;
```

3 Returns: error_code(static_cast<int>(e), future_category()).

```
error_condition make_error_condition(future_errc e) noexcept;
```

4 Returns: error_condition(static_cast<int>(e), future_category()).

### 30.6.3 Class future_error [futures.future_error]

```
namespace std {
class future_error : public logic_error {
public:
future_error(error_code ec); // exposition only

const error_code& code() const noexcept;
const char* what() const noexcept;
};
}
```

```
const error_code& code() const noexcept;
```

1 Returns: The value of ec that was passed to the object's constructor.

```
const char* what() const noexcept;
```

2 Returns: An NTBS incorporating code().message().

### 30.6.4 Shared state [futures.state]

1 Many of the classes introduced in this sub-clause use some state to communicate results. This shared state consists of some state information and some (possibly not yet evaluated) result, which can be a (possibly void) value or an exception. [ Note: Futures, promises, and tasks defined in this clause reference such shared state. — end note ]

2 [Note: The result can be any kind of object including a function to compute that result, as used by async when policy is launch::deferred. — end note]

3 An asynchronous return object is an object that reads results from a shared state. A waiting function of an asynchronous return object is one that potentially blocks to wait for the shared state to be made ready. If a waiting function can return before the state is made ready because of a timeout (30.2.5), then it is a timed waiting function, otherwise it is a non-timed waiting function.

4 An asynchronous provider is an object that provides a result to a shared state. The result of a shared state is set by respective functions on the asynchronous provider. [ Note: Such as promises or tasks. — end note ] The means of setting the result of a shared state is specified in the description of those classes and functions that create such a state object.

5 When an asynchronous return object or an asynchronous provider is said to release its shared state, it means: — if the return object or provider holds the last reference to its shared state, the shared state is destroyed; and — the return object or provider gives up its reference to its shared state.

6 When an asynchronous provider is said to make its shared state ready, it means: — first, the provider marks its shared state as ready; and — second, the provider unblocks any execution agents waiting for its shared state to become ready.

7 When an asynchronous provider is said to abandon its shared state, it means: — first, if that state is not ready, the provider — stores an exception object of type future_error with an error condition of broken_promise within its shared state; and then — makes its shared state ready; — second, the provider releases its shared state.

8 A shared state is ready only if it holds a value or an exception ready for retrieval. Waiting for a shared state to become ready may invoke code to compute the result on the waiting thread if so specified in the description of the class or function that creates the state object.

9 Calls to functions that successfully set the stored result of a shared state synchronize with (1.10) calls to functions successfully detecting the ready state resulting from that setting. The storage of the result (whether normal or exceptional) into the shared state synchronizes with (1.10) the successful return from a call to a waiting function on the shared state.

10 Some functions (e.g., promise::set_value_at_thread_exit) delay making the shared state ready until the calling thread exits. The destruction of each of that thread's objects with thread storage duration (3.7.2) is sequenced before making that shared state ready.

11 Access to the result of the same shared state may conflict (1.10). [ Note: this explicitly specifies that the result of the shared state is visible in the objects that reference this state in the sense of data race avoidance (17.6.5.9). For example, concurrent accesses through references returned by shared_future::get() (30.6.7) must either use read-only operations or provide additional synchronization. — end note ]

### 30.6.5 Class template promise [futures.promise]

```
namespace std {
template <class R>
class promise {
public:
promise();
template <class Allocator>
promise(allocator_arg_t, const Allocator& a);
}
```

§ 30.6.5

