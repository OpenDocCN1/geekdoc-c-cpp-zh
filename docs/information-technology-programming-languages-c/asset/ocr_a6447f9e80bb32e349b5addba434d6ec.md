```
template <class Clock, class Duration>
bool try_lock_until(const chrono::time_point<Clock, Duration>& abs_time);
void unlock();
// 33.4.4.3.3, modifiers
void swap(unique_lock& u) noexcept;
mutex_type* release() noexcept;
// 33.4.4.4, observers
bool owns_lock() const noexcept;
explicit operator bool () const noexcept;
mutex_type* mutex() const noexcept;
private:
mutex_type* pm; // exposition only
bool owns; // exposition only
};
template<class Mutex> unique_lock(unique_lock<Mutex>) -> unique_lock<Mutex>;
template <class Mutex>
void swap(unique_lock<Mutex>& x, unique_lock<Mutex>& y) noexcept;
}
```

1 An object of type unique_lock controls the ownership of a lockable object within a scope. Ownership of the lockable object may be acquired at construction or after construction, and may be transferred, after acquisition, to another unique_lock object. Objects of type unique_lock are not copyable but are movable. The behavior of a program is undefined if the contained pointer pm is not null and the lockable object pointed to by pm does not exist for the entire remaining lifetime (6.8) of the unique_lock object. The supplied Mutex type shall meet the BasicLockable requirements (33.2.5.2).

2 [Note: unique_lock<Mutex> meets the BasicLockable requirements. If Mutex meets the Lockable requirements (33.2.5.3), unique_lock<Mutex> also meets the Lockable requirements; if Mutex meets the TimedLockable requirements (33.2.5.4), unique_lock<Mutex> also meets the TimedLockable requirements. —end note]

# 33.4.4.3.1 unique_lock constructors, destructor, and assignment [thread.lock.unique.cons]

```
unique_lock() noexcept;
```

+   1 Effects: Constructs an object of type unique_lock.
+   2 Postconditions: pm == 0 and owns == false.

```
explicit unique_lock(mutex_type& m);
```

+   3 Requires: If mutex_type is not a recursive mutex the calling thread does not own the mutex.
+   4 Effects: Constructs an object of type unique_lock and calls m.lock().
+   5 Postconditions: pm == addressof(m) and owns == true.

```
unique_lock(mutex_type& m, defer_lock_t) noexcept;
```

+   6 Effects: Constructs an object of type unique_lock.
+   7 Postconditions: pm == addressof(m) and owns == false.