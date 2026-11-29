Is such complication of the code worthwhile? Without looking at the code “hidden in the ... ” we cannot tell, but we should definitely not use a lock_guard just out of unwillingness to consider where locking is needed. Minimizing the size of critical sections is in general a useful thing to do.

If nothing else, it forces us to think about exactly where a lock is needed and why.

So, a lock_guard (and also a unique_lock) is a resource handle (“a guard”) for an object that you can lock to acquire ownership and unlock to release.

# lock_guard

lockable object

# Section 42.3.1.4

# lock_guard and unique_lock

Such an object is called a lockable object. The obvious lockable object is of a standard-library mutex type, but users can define their own.

A lock_guard is a very simple class with no interesting operations. All it does is RAII for a mutex. To get an object that provides RAII and operations on a contained mutex, we use a unique_lock:

# unique_lock<M> (iso.30.4.2)

m is a lockable object

```
unique_lock lck {};
```

Default constructor: lck does not hold a mutex;

```
noexcept
```