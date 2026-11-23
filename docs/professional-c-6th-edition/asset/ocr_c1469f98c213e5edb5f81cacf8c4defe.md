the upcoming example, for instance, by using relaxed atomics (not further discussed), using a regular bool instead of an atomic<bool>, and so on. The pattern becomes sensitive to data races, and it is hard to get right. The irony is that using call_once() will usually be faster, and using a magic static (if applicable) will be even faster.

> **NOTE** Function-local static variables are called magic statics or thread-safe statics. C++ guarantees that such local static variables are initialized in a thread-safe fashion, so you don't need any manual thread synchronization. An example of using a magic static is given in Chapter 33, “Applying Design Patterns,” with the discussion of the singleton pattern.

> **WARNING** Avoid the double-checked locking pattern! Instead, use other mechanisms such as simple locks, atomic variables, call_once(), magic statics, and so on.

Double-checked locking could, for example, be used to make sure that resources are initialized exactly once. The following example shows how you can implement this. It is called the double-checked locking pattern because it is checking the value of the g_initialized variable twice, once before acquiring the lock and once right after acquiring the lock. The first g_initialized check is used to prevent acquiring a lock when it is not needed. The second check is required to make sure that no other thread performed the initialization between the first g_initialized check and acquiring the lock.

```
void initializeSharedResources()
{
    // ... Initialize shared resources to be used by multiple threads.
    println("Shared resources initialized.");
}

atomic<bool> g_initialized { false };
mutex g_mutex;

void processingFunction()
{
    if (!g_initialized) {
        unique_lock lock { g_mutex };
        if (!g_initialized) {
            initializeSharedResources();
            g_initialized = true;
        }
    }
    print("*");
}
```