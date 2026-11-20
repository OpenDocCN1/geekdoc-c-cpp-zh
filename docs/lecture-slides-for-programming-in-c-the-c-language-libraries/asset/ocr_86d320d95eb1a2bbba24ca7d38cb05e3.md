+   std::lock_guard is RAII class for mutexes

+   declaration:

```
template <class T> class lock_guard;
```

+   template parameter T specifies type of mutex (e.g., std::mutex, std::recursive_mutex)

+   avoids problem of inadvertently forgetting to release mutex (e.g., due to exception or forgetting unlock call)

+   constructor takes mutex as argument

+   not movable and not copyable

+   acquires mutex in constructor

+   releases mutex in destructor

+   since language ensures that all objects destroyed at end of lifetime, release of mutex guaranteed (even if some code skipped due to thrown exception)

+   advisable to use lock_guard instead of calling lock and unlock explicitly