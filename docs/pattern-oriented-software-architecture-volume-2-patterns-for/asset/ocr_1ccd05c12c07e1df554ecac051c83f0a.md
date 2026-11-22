A pointer to a lock, rather than a lock object, should be used in a guard class implementation to prevent copying or assigning a lock, which is erroneous, as discussed in the Wrapper Facade pattern [47].

In addition, it is useful to add a flag, such as the owner_ flag in the Thread_Mutex_Guard example above, that indicates whether or not a guard acquired the lock successfully. The flag can also indicate failures that arise from 'order of initialization bugs' if static/global locks are used erroneously [LGS99]. By checking this flag in the guard's destructor, a subtle run-time error can be avoided that would otherwise occur if the lock was released when it was not held by the guard.

+   2 Let critical sections correspond to the scope and lifetime of a guard object. To protect a critical region from concurrent access, scope it—if this has not already been done—and create a guard object on the stack as the first statement within the scope. The constructor of the guard class acquires the lock automatically. When leaving the scope of the critical section, the guard's destructor is called automatically, which releases the lock. Due to the semantics of C++ destructors, guarded locks will be released even if C++ exceptions are thrown from within the critical section.

+   The Scoped Locking idiom resolves the original problems with the Hit_Counter class in our multi-threaded Web server:

```
class Hit_Counter {
public:
  // Increment the hit count for a URL <path> name.
  bool increment (const string &path) {
    // Use Scoped Locking to acquire and release
    // the <lock_> automatically.
    Thread_Mutex_Guard (lock_);
    Table_Entry *entry = lookup_or_create (path);
    if (entry == 0)
      return false; // Destructor releases <lock_>
    else {
      // Increment hit count for this <path> name.
      entry->increment_hit_count ();
      return true; // Destructor releases <lock_>
    }
  }
  // Other public methods omitted.
}
```