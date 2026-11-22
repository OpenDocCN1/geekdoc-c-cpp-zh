In addition to the complexities outlined in Challenge 3: Concurrency, concurrent programming is also harder than sequential programming due to the need to synchronize access to shared resources. For example, threads that run concurrently can access the same objects or variables simultaneously, and potentially corrupt their internal states. To prevent this problem, code that should not execute concurrently in objects or functions can be synchronized within a critical section. A critical section is a sequence of instructions that obeys the following invariant: while one thread or process is executing in the critical section, no other thread or process can execute in the same critical section [Tan95];

```
// Do something
lock.acquire();
// Begin critical section
operation1();
...
operation n();
lock.release();
// End critical section
// Do something else
```

A common way to implement a critical section in object-oriented programs is to hard-code some type of lock object into a class or component. For example, a mutual exclusion (mutex) object is a type of lock that must be acquired and released serially. If multiple threads attempt to acquire the mutex simultaneously, only one thread will succeed. The others must wait until the mutex is released, after which all waiting threads will compete again for the lock [Tan92]. Other types of locks, such as semaphores and readers/writer locks, use a similar acquire/release protocol [McK95].

Unfortunately, programming these locking techniques using low-level operating system APIs yields two drawbacks:

+   - Error-prone. Explicitly acquiring a lock before entering a critical section and explicitly releasing it when exiting a critical section is surprisingly hard. In particular, if a critical section has multiple return paths, the lock must be released explicitly in all of them. This usage is a common source of subtle programming errors, because it is easy to forget to release a lock in one of the return paths, particularly if exceptions are thrown in the block. If the lock