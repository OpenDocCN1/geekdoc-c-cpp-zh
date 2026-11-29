If you need a different kind of mutex, use one offered by a specific system or write it yourself.

# 42.3.1.1 mutex and recursive_mutex

Class mutex offers a simple set of operations:

# mutex (§iso.30.4.12.1)

```
mutex m {};
```

Default constructor: m is not owned by any thread; constexpr; noexcept m.mutex()

Destructor: undefined behavior if owned

```
m.lock()
```

Acquire m; block until ownership is acquired

```
m.try_lock()
```

Try to acquire m; did acquisition succeed?

```
m.unlock()
```

Release m

ptg10564057

# native_handle_type

An implementation-defined system mutex type

```
nh=m.native_handle() nh is the system handle for the mutex m
```

A mutex cannot be copied or moved. Think of a mutex as a resource, rather than a handle of a resource. In fact, a mutex is typically implemented as a handle to a system resource, but since that system resource cannot be