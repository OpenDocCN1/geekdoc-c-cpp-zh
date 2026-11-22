# # Strategized Locking

The Strategized Locking design pattern parameterizes synchronization mechanisms that protect a component's critical sections from concurrent access.

# ## Example

A key component for implementing high-performance Web servers is a file cache, which maps URL path names to memory-mapped files or open file handles [HS98]. When a client requests a URL that is in the cache, the Web server can transfer the file contents to the client immediately without accessing slower secondary storage via multiple read() and write() operations.

A file cache implementation for a portable high-performance should run efficiently on a range of multi-threaded and single-threaded operating systems. One way to achieve this portability is to develop multi-file cache classes:

```
// A single-threaded file cache implementation.
class File_Cache_ST {
public:
  // Returns a pointer to the memory-mapped file
  // containing the requested URL path name.
  const void *lookup (const char str[]) const {
    // Acquire a read lock (concurrent string access) const
    // if multiple threads are running we're
    // single-threaded.
    const void *file_pointer = 0;

    // ... look up the file in the cache, mapping it
    // into memory if it's not currently in the cache.
    return file_pointer;
  }

private:
  // File cache implementation...
  // No lock required because we are
  // single-threaded.
};
```

```
// A multi-threaded file cache implementation.
class File_Cache_Thread_Mutex {
public:
  // Returns a pointer to the memory-mapped file
  // containing the requested URL path name.
  const void *lookup (const char str[]) const {
    // Acquire a read lock (concurrent string access) const
    // to serialize access to the cache.
    Thread_Mutex::Acquire (read_lock_);

    const void *file_pointer = 0;

    // ... look up the file in the cache, mapping it
    // into memory if it's not currently in the cache.
    return file_pointer;
  }

private:
  // File cache implementation...
  // Synchronization strategy...
  mutable Thread_Mutex read_lock_;
};
```

These two implementations form part of a component family whose classes differ only in their synchronization strategy. One component in the family--class File_Cache_ST--implements a single-threaded file cache with no locking. The other component--class File_Cache_Thread_Mutex--implements a file class that uses a mutex to serialize multiple threads that access the cache concurrently. Maintaining separate implementations of these file cache components can