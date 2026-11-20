The PPL defines the `critical_section` class that you can use to identify sequences of statements that must not be executed in parallel.

# Using critical_section Objects

There is only one constructor for the `critical_section` class, so creating an object is very simple:

```
Concurrency::critical_section cs;
```

This creates the object `cs`. A `critical_section` object is a mutex. The name mutex is a contraction of mutual exclusion object. A mutex allows multiple threads of execution to access a given resource, but only one at a time. It provides a mechanism for the thread to lock the resource that it is currently using. All other threads then must wait until the resource is unlocked before another thread can access it.

# Locking and Unlocking a Section of Code

Once you have created a `critical_section` object, you can apply a lock to a section of code by calling the `lock()` member function as follows:

```
cs.lock(); // Lock the statements that follow
```

The statements that follow this call to the `lock()` member function can be executed by only one thread at a time. All other threads are excluded until the `unlock()` method for the mutex is called, like this:

```
cs.lock(); // Lock the statements that follow
// Code that must be single threaded . . .
cs.unlock(); // Release the lock
```

Once the `unlock()` method for the `critical_section` object has been called, another thread of execution may apply a lock to the code section and execute it.

If a task calls `lock()` for a `critical_section` object, and the code is already being executed by another task, the call to `lock()` will block. In other words, execution of the task trying to lock the code section cannot continue. In many situations this may be inconvenient. It can be the case that there are several different code sections controlled by other mutexes, and if another section is not locked, you could execute that section. In situations where you don't want the call to lock a section of code to block because there are other things you can do, you can use the `try_lock()` member function:

```
if(cs.try_lock())
{
// Code that must be single threaded . . .
cs.unlock(); // Release the lock
}
else
// Do something else . . .
```

The `try_lock()` function does not block if a lock cannot be obtained, but returns a `bool` value that is true if a lock is obtained, and `false` otherwise.