
additional responsibilities to objects dynamically, whereas the Thread-Safe Interface pattern focuses on the static partitioning of method responsibilities in component classes.

Components designed according to the Strategized Locking pattern (333) should employ the Thread-Safe Interface pattern to ensure the component will function robustly and efficiently, regardless of the type of locking strategy that is selected.

Java implements locking at the method level via monitor objects (39 designated by the synchronized keyword. In Java, monitors are recursive. The problem of self-deadlock therefore cannot occur as long as developers reuse the same monitor, that is, synchronize on the same object. However, the problem of nested monitor locking [JS97a] [Lea99a] can occur in Java if multiple nested monitors are used carelessly.

The problem of locking overhead depends on which Java Virtual Machine [JVM] is used. If a specific JVM implements monitor inefficiently and monitors are acquired recursively, the Thread-Safe Interface pattern may be able to help improve component run-time performance.

### Credits
Thanks to Brad Appleton for comments on this pattern. Prashar Jain provided the Thread-Safe Interface variants and the Java nested monitor lockout discussion.

## Double-Checked Locking Optimization

The Double-Checked Locking Optimization design pattern reduces contention and synchronization overhead whenever critical sections of code must acquire locks in a thread-safe manner just once during program execution.

### Also Known As
Lock Hint [Bir91]

### Example
The Singleton pattern ensures a class has only one instance and provides a global access point to that instance. The following C++ code shows the canonical implementation of Singleton from [GoF95]:

```
class Singleton {
public:
    static Singleton *instance () {
        if (instance_ == 0) {
            // Enter critical section.
            instance_ = new Singleton ();
            // Leave critical section.
        }
        return instance_;
    }

    void method_1 (); // Other methods omitted.
private:
    static Singleton *instance_;
    // Initialized to 0 by the compiler/linker.
};
```

Applications use the static instance() method to retrieve a pointer to the Singleton and then invoke public methods:

```
Singleton::instance ()->method_1 ();
```

Unfortunately the canonical implementation of the Singleton pattern shown above is problematic on platforms with preemptive multi-tasking or true hardware parallelism. In particular, the Singleton constructor can be called multiple times if

- Multiple pre-emptive threads invoke Singleton::instance() simultaneously before it is initialized and
- Multiple threads execute the dynamic initialization of the Singleton constructor within the critical section.

At best calling the Singleton constructor multiple times will cause a memory leak. At worst it can have disastrous consequences if singleton initialization is not idempotent.

To protect the critical section from concurrent access we could apply the Scoped Locking idiom (345) to acquire and release a mutex lock automatically:

```
class Singleton {
public:
    static Singleton *instance () {
        // Scoped Locking acquires <singleton_lock_>.
        Guard<Thread_Mutex> guard (singleton_lock_);
        if (instance_ == 0)
            instance_ = new Singleton;
        return instance_;
        // Destructor releases lock automatically.
    }

private:
    static Singleton *instance_;
    static Thread_Mutex singleton_lock_;
};
```

Assuming singleton_lock_ is initialized correctly, Singleton is now thread-safe. The additional locking overhead may be excessive, however. In particular every call to instance () now acquires and releases the lock, even though the critical section should be executed just once. By placing the guard inside the conditional check, we can remove the locking overhead:

```
static Singleton *instance () {
    if (instance_ == 0) {
        Guard<Thread_Mutex> guard (singleton_lock_);
        // Only come here if <instance_>
        // has not been initialized yet.
        instance_ = new Singleton;
    }
    return instance_;
}
```

Unfortunately, this solution does not provide thread-safe initialization because a race condition in multi-threaded applications can cause multiple initializations of Singleton. For example, consider two threads that simultaneously check for instance_ == 0. Both will succeed, one will acquire the lock via the guard and the other will block. After the first thread initializes Singleton and releases the lock, the blocked thread will obtain the lock and erroneously initialize Singleton a second time.

### Context

An application containing shared resources accessed concurrently by multiple threads.

### Problem

Concurrent applications must ensure that certain portions of their code execute serially to avoid race conditions when accessing and modifying shared resources. A common way of avoiding race conditions is to serialize access to the shared resources' critical sections via locks, such as mutexes. Every thread that wants to enter a critical section must first acquire a lock. If this lock is already owned by another thread, the thread will block until the lock is released and the lock can be acquired.

The serialization approach outlined above can be inappropriate for objects or components that require 'just once' initialization. For example, the critical section code in our Singleton example must be executed just once during its initialization. However, every method call on the singleton acquires and releases the mutex lock, which can incur excessive overhead [PLoPD3]. To avoid this overhead, programmers of concurrent applications may revert to using global variables rather than applying the Singleton pattern. Unfortunately, this 'solution' has two drawbacks [LGS99]:

- It is non-portable because the order in which global objects defined in different files are constructed is often not specified.
- It is overly resource consumptive because global variables will be created even if they are not used.

### Solution

Introduce a flag that provides a 'hint' about whether it is necessary to execute a critical section before acquiring the lock that guards it. If this code need not be executed the critical section is skipped, thereby avoiding unnecessary locking overhead. The general pseudo-code design of this code is shown below:

```
// Perform first-check to evaluate 'hint'.
// (first_time_in_flag is FALSE) {
    acquire the mutex
    // Perform double-check to avoid race condition.
    if (first_time_in_flag is FALSE) {
        execute the critical section
        set first_time_in_flag to TRUE
    }
    release the mutex
}
```

### Implementation

The Double-Checked Locking Optimization pattern can be implemented via three activities:

- Implement the critical section to be executed just once. This critical section performs operations, such as initialization logic, that are executed just once in a program.
  - For example, a singleton is initialized just once in a program. The call to the singleton's constructor is thus executed only once in a critical section, regardless of the number of times the accessor method `singleton::instance()` is called.

- Implement the locking logic. The locking logic serializes access to the critical section of code that is executed just once. To implement this locking logic we can employ the Scoped Locking idiom (345) to ensure that the lock is acquired automatically when the appropriate scope is entered and released automatically when it goes out of scope.
  - In accordance with the Scoped Locking idiom (345) a `Thread_Mutex singleton_lock_` is used to ensure that the singleton's constructor doesn't execute concurrently.

This lock must be initialized prior to the first call to the code that is executed just once. In C++, one way to ensure that a lock is initialized prior to its first use is to define it as a static object, as shown in the Example section. Unfortunately the C++ language specification does not guarantee the order of initialization of static objects that are defined in separate compilation units. As a result, different C++ compiler and linker platforms may behave inconsistently and the lock may not be initialized when it is first accessed.

A better way to avoid this problem is to use the Object Lifetime Manager pattern [LGS99]. This pattern defines a portable object manager component that governs the entire lifetime of global or static objects as follows:

- The object manager creates these objects prior to their first use and
- It ensures they are destroyed properly at program termination

For example, the lock can be placed under the control of an object manager that will ensure it is initialized before any singleton attempts to use the lock to serialize its initialization. The object manager can also delete the singleton when the program terminates, thereby
