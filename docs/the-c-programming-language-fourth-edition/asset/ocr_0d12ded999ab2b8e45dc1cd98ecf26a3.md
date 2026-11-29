Exchange the values of pr and pr2; noexcept

```
fu=pr.g et_future()
```

fu is the future corresponding to pr

```
pr.set_value(x)
```

The result of the task is the value x

```
pr.set_value()
```

Set the result of the task for a void future

```
pr.set_exception(p)
```

The result of the task is the exception

pointed to by p; p is an exception_ptr

# Threads and Tasks

# Chapter 42

# promise<T> (continued) (§iso.30.6.5)

```
pr.set_value_at_thread_exit(x)
```

The result of the task is the value x;

don't make the result ready until thread exit

```
pr.set_exception_at_thread_exit(p)
```

The result of the task is the exception

pointed to by p; p is an exception_ptr;