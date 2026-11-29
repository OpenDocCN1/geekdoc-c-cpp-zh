Does pt have a shared state? It does if it has had a task given to it and not been moved from; noexcept

```
fu=pt.get_future()
```

fu is the future for pt's promise;

throws future_error if called twice

```
pt()(args)
```

Execute f(args);

a return x in f() does a set_value(x) to pt's promise, a throw x in f()) does a set_exception(px) to pt's promise; px is an exception_ptr to x pt.make_ready_at_exit(args)

Call f(args); don't make the result available until thread exit

```
pt.reset()
```

Reset to initial state; abandon the old state

```
swap(pt,pt2) pt.swap(pt2)
```

uses_allocator<PT,A> true_type if PT uses allocator type A A packaged_task can be moved but not copied. A packaged_task may copy its task, and a copy of a ptg10564057 task is assumed to yield the same result as the original. This is important because a task may be moved with its packaged_task onto the stack of a new thread.

To abandon a shared state (as is done by the destructor and the move) means making it ready. If there is no value or exception stored, a pointer to