A deadlock would occur

# resource_unavailable_tr y_again

Some native handle is not available

# operation_not_permitted

The thread is not allowed to perform the operation

# device_or_resource_busy

Some native handle is already locked

# invalid_argument

A constructor native handle argument is bad

For example:

1224

# Threads and Tasks

# Chapter 42

```
mutex mtx;
try {
mtx.lock();
mtx.lock(); // try to lock a second time
}
catch (system_error& e) {
mtx.unlock();
}
```