# Double-Checked Locking Optimization

The Double-Checked Locking Optimization design pattern reduces contention and synchronization overhead whenever critical sections of code must acquire locks in a thread-safe manner just once during program execution.

**Also Known As** Lock Hint [Bir91]

**Example** The Singleton pattern ensures a class has only one instance and provides a global access point to that instance. The following C++ code shows the canonical implementation of Singleton from [GoF95]:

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

+   - Multiple pre-emptive threads invoke Singleton::instance() simultaneously before it is initialized and
+   - Multiple threads execute the dynamic initialization of the Singleton constructor within the critical section.