+   • Class std::timed_mutex is a simple mutex that additionally allows you to pass a duration or a timepoint that defines how long it tries to acquire a lock. For this, try_lock_for() and try_lock_until() are provided.

+   • Class std::recursive_timed_mutex is a mutex that allows multiple locks by the same thread with optional timeouts.

Table 18.7 lists the mutex operations, if available.

| Operation | Effect |
| :--- | :--- |
| `mutex m` | Default constructor; creates an unlocked mutex |
| `m.~mutex()` | Destroys the mutex (must not be locked) |
| `m.lock()` | Locks the mutex (blocks for lock; error if locked and not recursive) |
| `m.try_lock()` | Tries to lock the mutex (returns true if lock successful) |
| `m.try_lock_for(dur)` | Tries to lock for duration `dur` (returns true if lock successful) |
| `m.try_lock_until(tp)` | Tries to lock until timepoint `tp` (returns true if lock successful) |
| `m.unlock()` | Unlocks the mutex (undefined behavior if not locked) |
| `m.native_handle()` | Returns a platform-specific type `native_handle_type` for nonportable extensions |

Table 18.7. Operations of Mutex Classes, If Available

lock() might throw a std::system_error (see Section 4.3.1, page 43) with the following error codes (see Section 4.3.2, page 45):

+   • operation_not_permitted, if the thread does not have the privilege to perform the operation
+   • resource_deadlock_would_occur, if the platform detects that a deadlock would occur
+   • device_or_resource_busy, if the mutex is already locked and blocking is not possible

The behavior of a program is undefined if it unlocks a mutex object it doesn't own, destroys a mutex object owned by any thread, or if a thread terminates while owning a mutex object.

Note that try_lock_for() and try_lock_until() usually will differ when dealing with system-time adjustments (see Section 5.7.5, page 160, for details).

# Class lock_guard in Detail

Class std::lock_guard, introduced in Section 18.5.1, page 989, provides a very small interface to ensure that a locked mutex gets always freed when leaving the scope (see Table 18.8). Throughout its lifetime, it is always associated with a lock either explicitly requested or adopted at construction time.