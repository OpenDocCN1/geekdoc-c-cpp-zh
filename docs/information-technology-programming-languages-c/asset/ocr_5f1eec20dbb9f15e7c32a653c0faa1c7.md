```
template <class Clock, class Duration>
shared_lock(mutex_type& m, const chrono::time_point<Clock, Duration>& abs_time);
template <class Rep, class Period>
shared_lock(mutex_type& m, const chrono::duration<Rep, Period>& rel_time);
~shared_lock();

shared_lock(const shared_lock&) = delete;
shared_lock& operator=(const shared_lock&) = delete;

shared_lock(shared_lock&& u) noexcept;
shared_lock& operator=(shared_lock&& u) noexcept;
```

// 33.4.4.4.2, locking                                // blocking

```
void lock();
bool try_lock();
template <class Rep, class Period>
bool try_lock_for(const chrono::duration<Rep, Period>& rel_time);
template <class Clock, class Duration>
bool try_lock_until(const chrono::time_point<Clock, Duration>& abs_time);
void unlock();
```

// 33.4.4.4.3, modifiers

```
void swap(shared_lock& u) noexcept;
mutex_type* release() noexcept;
```

// 33.4.4.4.4, observers

```
bool owns_lock() const noexcept;
explicit operator bool() const noexcept;
mutex_type* mutex() const noexcept;
```

```
private:
mutex_type* pm;                                 // exposition only
bool owns;                                      // exposition only
};
```

```
template<class Mutex> shared_lock(shared_lock<Mutex>&&) -> shared_lock<Mutex>;

template <class Mutex>
void swap(shared_lock<Mutex>& x, shared_lock<Mutex>& y) noexcept;
}
```

1 An object of type shared_lock controls the shared ownership of a lockable object within a scope. Shared ownership of the lockable object may be acquired at construction or after construction, and may be transferred, after acquisition, to another shared_lock object. Objects of type shared_lock are not copyable but are movable. The behavior of a program is undefined if the contained pointer pm is not null and the lockable object pointed to by pm does not exist for the entire remaining lifetime (6.8) of the shared_lock object. The supplied Mutex type shall meet the shared mutex requirements (33.4.3.5).

2 [Note: shared_lock<Mutex> meets the TimedLockable requirements (33.2.5.4). — end note]

# 33.4.4.4.1 shared_lock constructors, destructor, and assignment [thread.lock.shared.cons]

```
shared_lock() noexcept;
```

+   1 Effects: Constructs an object of type shared_lock.

+   2 Postconditions: pm == nullptr and owns == false.