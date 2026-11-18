
Postcondition: get_id() == id()

```
template <class F, class ...Args> explicit thread(F&& f, Args&&... args);
```

Requires: F and each Ti in Args shall satisfy the MoveConstructible requirements. INVOKE(DECAY_COPY(std::forward<F>(f)), DECAY_COPY(std::forward<Args>(args))...) (20.8.2) shall be a valid expression.

Effects: Constructs an object of type thread. The new thread of execution executes INVOKE(DECAY_COPY(std::forward<F>(f)), DECAY_COPY(std::forward<Args>(args))...) with the calls to DECAY_COPY being evaluated in the constructing thread. Any return value from this invocation is ignored. [Note: This implies that any exceptions not thrown from the invocation of the copy of f will be thrown in the constructing thread, not the new thread. — end note] If the invocation of INVOKE(DECAY_COPY(std::forward<F>(f)), DECAY_COPY(std::forward<Args>(args))...) terminates with an uncaught exception, std::terminate shall be called.

Synchronization: The completion of the invocation of the constructor synchronizes with the beginning of the invocation of the copy of f.

Postconditions: get_id() != id(). *this represents the newly started thread.

Throws: system_error if unable to start the new thread.

### Error conditions

- resource_unavailable_try_again — the system lacked the necessary resources to create another thread, or the system-imposed limit on the number of threads in a process would be exceeded.

```
thread(thread& x) noexcept;
```

Effects: Constructs an object of type thread from x, and sets x to a default constructed state.

Postconditions: x.get_id() == id() and get_id() returns the value of x.get_id() prior to the start of construction.

## 30.3.1.3 thread destructor [thread.thread.destr]

```
~thread();
```

If joinable() then terminate(), otherwise no effects. [Note: Either implicitly detaching or joining a joinable() thread in its destructor could result in difficult to debug correctness (for detach) or performance (for join) bugs encountered only when an exception is raised. Thus the programmer must ensure that the destructor is never executed while the thread is still joinable. — end note]

## 30.3.1.4 thread assignment [thread.thread.assign]

```
thread& operator=(thread& x) noexcept;
```

Effects: If joinable(), calls terminate(). Otherwise, assigns the state of x to *this and sets x to a default constructed state.

Postconditions: x.get_id() == id() and get_id() returns the value of x.get_id() prior to the assignment.

## 30.3.1.5 thread members

[thread.thread.member]

```
void swap(thread& x) noexcept;
```

1 Effects: Swaps the state of *this and x.

```
bool joinable() const noexcept;
```

2 Returns: get_id() != id()

```
void join();
```

3 Requires: joinable() is true.

4 Effects: Blocks until the thread represented by *this has completed.

5 Synchronization: The completion of the thread represented by *this synchronizes with (1.10) the corresponding successful join() return. [ Note: Operations on *this are not synchronized. — end note ]

6 Postconditions: The thread represented by *this has completed. get_id() == id().

7 Throws: system_error when an exception is required (30.2.2).

8 Error conditions:

- resource_deadlock_would_occur — if deadlock is detected or this->get_id() == std::this_thread::get_id().
- no_such_process — if the thread is not valid.
- invalid_argument — if the thread is not joinable.

```
void detach();
```

9 Requires: joinable() is true.

10 Effects: The thread represented by *this continues execution without the calling thread blocking. When detach() returns, *this no longer represents the possibly continuing thread of execution. When the thread previously represented by *this ends execution, the implementation shall release any owned resources.

11 Postcondition: get_id() == id().

12 Throws: system_error when an exception is required (30.2.2).

13 Error conditions:

- no_such_process — if the thread is not valid.
- invalid_argument — if the thread is not joinable.

```
id get_id() const noexcept;
```

14 Returns: A default constructed id object if *this does not represent a thread, otherwise this->thread::get_id() for the thread of execution represented by *this.

## 30.3.1.6 thread static members

[thread.thread.static]

```
unsigned hardware_concurrency() noexcept;
```

§ 30.3.1.6

Returns: The number of hardware thread contexts. [ Note: This value should only be considered to be a hint. — end note ] If this value is not computable or well defined an implementation should return 0.

## 30.3.1.7 thread specialized algorithms

```
void swap(thread& x, thread& y) noexcept;
```

Effects: x.swap(y)

## 30.3.2 Namespace this_thread

```
namespace std {
namespace this_thread {
thread::id get_id() noexcept;

void yield() noexcept;
template <class Clock, class Duration>
void sleep_until(const chrono::time_point<Clock, Duration>& abs_time);
template <class Rep, class Period>
void sleep_for(const chrono::duration<Rep, Period>& rel_time);
}
}
```

```
thread::id this_thread::get_id() noexcept;
```

Returns: An object of type thread::id that uniquely identifies the current thread of execution. No other thread of execution shall have this id and this thread of execution shall always have this id. The object returned shall not compare equal to a default constructed thread::id.

```
void this_thread::yield() noexcept;
```

Effects: Offers the implementation the opportunity to reschedule.

Synchronization: None.

```
template <class Clock, class Duration>
void sleep_until(const chrono::time_point<Clock, Duration>& abs_time);
```

Effects: Blocks the calling thread for the absolute timeout (30.2.4) specified by abs_time.

Synchronization: None.

Throws: Nothing if Clock satisfies the TrivialClock requirements (20.11.3) and operations of Duration do not throw exceptions. [ Note: instantiations of time point types and clocks supplied by the implementation as specified in 20.11.7 do not throw exceptions. — end note ]

```
template <class Rep, class Period>
void sleep_for(const chrono::duration<Rep, Period>& rel_time);
```

Effects: Blocks the calling thread for the relative timeout (30.2.4) specified by rel_time.

Synchronization: None.

Throws: Nothing if operations of chrono::duration<Rep, Period> do not throw exceptions. [ Note: instantiations of duration types supplied by the implementation as specified in 20.11.7 do not throw exceptions. — end note ]

§ 30.3.2

## 30.4 Mutual exclusion [thread.mutex]

This section provides mechanisms for mutual exclusion: mutexes, locks, and call once. These mechanisms ease the production of race-free programs (1.10).

### Header <mutex> synopsis

```
namespace std {
class mutex;
class recursive_mutex;
class timed_mutex;
class recursive_timed_mutex;

struct defer_lock_t {};
struct try_to_lock_t {};
struct adopt_lock_t {};

constexpr defer_lock_t defer_lock {};
constexpr try_to_lock_t try_to_lock {};
constexpr adopt_lock_t adopt_lock {};

template <class Mutex> class lock_guard;
template <class Mutex> class unique_lock;

template <class Mutex>
void swap(unique_lock<Mutex>& x, unique_lock<Mutex>& y) noexcept;

template <class L1, class L2, class... L3> int try_lock(L1&, L2&, L3&...);
template <class L1, class L2, class... L3> void lock(L1&, L2&, L3&...);

struct once_flag {
constexpr once_flag() noexcept;
once_flag(const once_flag&) = delete;
once_flag& operator=(const once_flag&) = delete;
};

template<class Callable, class ...Args>
void call_once(once_flag& flag, Callable func, Args&&... args);
}
```

### 30.4.1 Mutex requirements [thread.mutex.requirements]

### 30.4.1.1 In general [thread.mutex.requirements.general]

A mutex object facilitates protection against data races and allows safe synchronization of data between execution agents (30.2.5). An execution agent owns a mutex from the time it successfully calls one of the lock functions until it calls unlock. Mutexes can be either recursive or non-recursive, and can grant simultaneous ownership to one or many execution agents. The mutex types supplied by the standard library provide exclusive ownership semantics: only one thread may own the mutex at a time. Both recursive and non-recursive mutexes are supplied.

### 30.4.1.2 Mutex types [thread.mutex.requirements.mutex]

The mutex types are the standard library types std::mutex, std::recursive_mutex, std::timed_mutex, and std::recursive_timed_mutex. They shall meet the requirements set out in this section. In this § 30.4.1.2
