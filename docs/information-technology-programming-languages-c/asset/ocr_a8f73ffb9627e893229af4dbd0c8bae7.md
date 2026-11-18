```
lock_guard(mutex_type& m, adopt_lock_t);
~lock_guard();

lock_guard(const lock_guard&) = delete;
lock_guard& operator=(const lock_guard&) = delete;

private:
mutex_type& pm; // exposition only
};
template<class Mutex> lock_guard(lock_guard<Mutex&>) -> lock_guard<Mutex>;
}
```

1 An object of type lock_guard controls the ownership of a lockable object within a scope. A lock_guard object maintains ownership of a lockable object throughout the lock_guard object's lifetime (6.8). The behavior of a program is undefined if the lockable object referenced by pm does not exist for the entire lifetime of the lock_guard object. The supplied Mutex type shall meet the BasicLockable requirements (33.2.5.2).

+   explicit lock_guard(mutex_type& m);
+   Requires: If mutex_type is not a recursive mutex, the calling thread does not own the mutex m.
+   Effects: As if by m.lock().
+   Postconditions: &pm == &m
+   lock_guard(mutex_type& m, adopt_lock_t);
+   Requires: The calling thread owns the mutex m.
+   Postconditions: &pm == &m
+   Throws: Nothing.
+   ~lock_guard();
+   Effects: As if by pm.unlock().

# 33.4.4.2 Class template scoped_lock [thread.lock.scoped]

```
namespace std {
template<class... MutexTypes>
class scoped_lock {
public:
using mutex_type = Mutex; // If MutexTypes... consists of the single type Mutex

explicit scoped_lock(MutexTypes&... m);
explicit scoped_lock(MutexTypes&... m, adopt_lock_t);
~scoped_lock();

scoped_lock(const scoped_lock&) = delete;
scoped_lock& operator=(const scoped_lock&) = delete;

private:
tuple<MutexTypes&...> pm; // exposition only
};
template<class... MutexTypes>
scoped_lock(scoped_lock<MutexTypes...>) -> scoped_lock<MutexTypes...>;
}
```