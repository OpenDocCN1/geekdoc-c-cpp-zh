
```cpp
broken_promise = implementation-defined,
    future_already_retrieved = implementation-defined,
    promise_already_satisfied = implementation-defined,
    no_state = implementation-defined
};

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

template <> struct is_error_code_enum<future_errc> : public true_type {};
error_code make_error_code(future_errc e) noexcept;
error_condition make_error_condition(future_errc e) noexcept;

const error_category& future_category() noexcept;

class future_error;

template <class R> class promise;
template <class R> class promise<R&>;
template <> class promise<void>;

template <class R>
    void swap(promise<R>& x, promise<R>& y) noexcept;

template <class R, class Alloc>
    struct uses_allocator<promise<R>, Alloc>;

template <class R> class future;
template <class R> class future<R&>;
template <> class future<void>;

template <class R> class shared_future;
template <class R> class shared_future<R&>;
template <> class shared_future<void>;

template <class> class packaged_task; // not defined
template <class R, class... ArgTypes>
    class packaged_task<R(ArgTypes...)>;

template <class R, class... ArgTypes>
    void swap(packaged_task<R(ArgTypes...)>&, packaged_task<R(ArgTypes...)>&) noexcept;

template <class R, class Alloc>
    struct uses_allocator<packaged_task<R>, Alloc>;
```

template <class F, class... Args>
  future<invoke_result_t<decay_t<F>, decay_t<Args>...>>
  async(F&& f, Args&&... args);
template <class F, class... Args>
  future<invoke_result_t<decay_t<F>, decay_t<Args>...>>
  async(launch policy, F&& f, Args&&... args);
}

1 The enum type launch is a bitmask type (20.4.2.1.4) with elements launch::async and launch::deferred.
[Note: Implementations can provide bitmasks to specify restrictions on task interaction by functions launched
by async() applicable to a corresponding subset of available launch policies. Implementations can extend
the behavior of the first overload of async() by adding their extensions to the launch policy under the "as if"
rule. — end note]

2 The enum values of future_errc are distinct and non-zero.

### 33.6.3 Error handling

```
const error_category& future_category() noexcept;
```

1 Returns: A reference to an object of a type derived from class error_category.

2 The object's default_error_condition and equivalent virtual functions shall behave as specified for
the class error_category. The object's name virtual function shall return a pointer to the string
"future".

```
error_code make_error_code(future_errc e) noexcept;
```

3 Returns: error_code(static_cast<int>(e), future_category()).

```
error_condition make_error_condition(future_errc e) noexcept;
```

4 Returns: error_condition(static_cast<int>(e), future_category()).

### 33.6.4 Class future_error

```
namespace std {
  class future_error : public logic_error {
  public:
    explicit future_error(future_errc e);

    const error_code& code() const noexcept;
    const char* what() const noexcept;

  private:
    error_code ec_;        // exposition only
  };
}
```

```
explicit future_error(future_errc e);
```

1 Effects: Constructs an object of class future_error and initializes ec_ with make_error_code(e).

```
const error_code& code() const noexcept;
```

2 Returns: ec_.

```
const char* what() const noexcept;
```

3 Returns: An NTBS incorporating code().message().

### 33.6.5 Shared state [futures.state]

Many of the classes introduced in this subclause use some state to communicate results. This *shared state* consists of some state information and some (possibly not yet evaluated) *result*, which can be a (possibly void) value or an exception. [Note: Futures, promises, and tasks defined in this clause reference such shared state. — end note]

[Note: The result can be any kind of object including a function to compute that result, as used by `async` when `policy` is `launch::deferred`. — end note]

An *asynchronous return object* is an object that reads results from a shared state. A *waiting function* of an asynchronous return object is one that potentially blocks to wait for the shared state to be made ready. If a waiting function can return before the state is made ready because of a timeout (33.2.5), then it is a *timed waiting function*, otherwise it is a *non-timed waiting function*.

An *asynchronous provider* is an object that provides a result to a shared state. The result of a shared state is set by respective functions on the asynchronous provider. [Note: Such as promises or tasks. — end note] The means of setting the result of a shared state is specified in the description of those classes and functions that create such a state object.

When an asynchronous return object or an asynchronous provider is said to release its shared state, it means:

- if the return object or provider holds the last reference to its shared state, the shared state is destroyed; and
- the return object or provider gives up its reference to its shared state; and
- these actions will not block for the shared state to become ready, except that it may block if all of the following are true: the shared state was created by a call to `std::async`, the shared state is not yet ready, and this was the last reference to the shared state.

When an asynchronous provider is said to make its shared state ready, it means:

- first, the provider marks its shared state as ready; and
- second, the provider unblocks any execution agents waiting for its shared state to become ready.

When an asynchronous provider is said to abandon its shared state, it means:

- first, if that state is not ready, the provider stores an exception object of type `future_error` with an error condition of `broken_promise` within its shared state; and then
- makes its shared state ready;
- second, the provider releases its shared state.

A shared state is *ready* only if it holds a value or an exception ready for retrieval. Waiting for a shared state to become ready may invoke code to compute the result on the waiting thread if so specified in the description of the class or function that creates the state object.

Calls to functions that successfully set the stored result of a shared state synchronize with (4.7) calls to functions successfully detecting the ready state resulting from that setting. The storage of the result (whether normal or exceptional) into the shared state synchronizes with (4.7) the successful return from a call to a waiting function on the shared state.

Some functions (e.g., `promise::set_value_at_thread_exit`) delay making the shared state ready until the calling thread exits. The destruction of each of that thread's objects with thread storage duration (6.7.2) is sequenced before making that shared state ready.

Access to the result of the same shared state may conflict (4.7). [Note: This explicitly specifies that the result of the shared state is visible in the objects that reference this state in the sense of data race avoidance (20.5.5.9). For example, concurrent accesses through references returned by shared_future::get() (33.6.8) must either use read-only operations or provide additional synchronization. — end note]

### 33.6.6 Class template promise [futures.promise]

```
namespace std {
template <class R>
class promise {
public:
  promise();
  template <class Allocator>
  promise(allocator_arg_t, const Allocator& a);
  promise(promise& rhs) noexcept;
  promise(const promise& rhs) = delete;
  ~promise();

  // assignment
  promise& operator=(promise& rhs) noexcept;
  promise& operator=(const promise& rhs) = delete;
  void swap(promise& other) noexcept;

  // retrieving the result
  future<R> get_future();

  // setting the result
  void set_value(see below);
  void set_exception(exception_ptr p);

  // setting the result with deferred notification
  void set_value_at_thread_exit(see below);
  void set_exception_at_thread_exit(exception_ptr p);
};

template <class R>
void swap(promise<R>& x, promise<R>& y) noexcept;

template <class R, class Alloc>
struct uses_allocator<promise<R>, Alloc>;
}
```

1 The implementation shall provide the template promise and two specializations, promise<R&> and promise<void>. These differ only in the argument type of the member functions set_value and set_value_at_thread_exit, as set out in their descriptions below.

2 The set_value, set_exception, set_value_at_thread_exit, and set_exception_at_thread_exit member functions behave as though they acquire a single mutex associated with the promise object while updating the promise object.

3 Requires: Alloc shall be an Allocator (20.5.3.5).

```
promise();
template <class Allocator>
promise(allocator_arg_t, const Allocator& a);
```
