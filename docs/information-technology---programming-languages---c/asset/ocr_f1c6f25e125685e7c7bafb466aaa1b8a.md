21 Throws: system_error when an exception is required (30.2.2).

# 22 Error conditions:

+   — operation_not_permitted — if on entry owns is false.

# 30.4.2.2.3 unique_lock modifiers [thread.lock.unique.mod]

```
void swap(unique_lock& u) noexcept;
```

+   1 Effects: Swaps the data members of *this and u.

```
mutex_type *release()) noexcept;
```

+   2 Returns: The previous value of pm.

+   3 Postconditions: pm == 0 and owns == false.

```
template <class Mutex> void swap(unique_lock<Mutex>& x, unique_lock<Mutex>& y) noexcept;
```

+   4 Effects: x.swap(y)

# 30.4.2.2.4 unique_lock observers [thread.lock.unique.obs]

```
bool owns_lock() const noexcept;
```

+   1 Returns: owns

```
explicit operator bool() const noexcept;
```

+   2 Returns: owns

```
mutex_type *mutex() const noexcept;
```

+   3 Returns: pm

# 30.4.3 Generic locking algorithms [thread.lock.algorithm]

```
template <class L1, class L2, class... L3> int try_lock(L1&, L2&, L3&...);
```

+   1 Requires: Each template parameter type shall meet the Lockable requirements. [Note: The unique_lock class template meets these requirements when suitably instantiated. — end note]

+   2 Effects: Calls try_lock() for each argument in order beginning with the first until all arguments have been processed or a call to try_lock() fails, either by returning false or by throwing an exception. If a call to try_lock() fails, unlock() shall be called for all prior arguments and there shall be no further calls to try_lock().

+   3 Returns: -1 if all calls to try_lock() returned true, otherwise a 0-based index value that indicates the argument for which try_lock() returned false.

```
template <class L1, class L2, class... L3> void lock(L1&, L2&, L3&...);
```

+   4 Requires: Each template parameter type shall meet the Lockable requirements. [Note: The unique_lock class template meets these requirements when suitably instantiated. — end note]

+   5 Effects: All arguments are locked via a sequence of calls to lock(), try_lock(), or unlock() on each argument. The sequence of calls shall not result in deadlock, but is otherwise unspecified. [ Note: A