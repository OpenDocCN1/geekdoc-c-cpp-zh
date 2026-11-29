| promise<T> (continued) (§iso.30.6.5) | |
|---|---|
| `pr.set_value_at_thread_exit(x)` | The result of the task is the value x; don't make the result ready until thread exit |
| `pr.set_exception_at_thread_exit(p)` | The result of the task is the exception pointed to by p; p is an exception_ptr; don't make the result ready until thread exit |
| `swap(pr,pr2)` | `pr.swap(pr2); noexcept` |

There are no copy operations for a promise.

A set function throws future_error if a value or exception is already set.

It is only possible to transmit a single result value through a promise. That may seem restrictive, but remember that the value is moved into and out of the shared state, rather than copied, so that we can cheaply pass a collection of objects. For example:

```
~~~cpp
promise<map<string,int>> pr;
map<string,int> m;
// ... fill m with a million <string,int> pairs ...
pr.set_value(m);
~~~
```

A task may then extract that map from a corresponding future at essentially zero cost.

# 42.4.3 packaged_task

A packaged_task holds a task and a future/promise pair.

![](bbox=[0.148, 0.538, 0.847, 0.668])

We pass a task (a function or a function object) that we want executed to a packaged_task. When our task executes a return x, it causes a set_value(x) on the packaged_task's promise. Similarly, a throw x causes a set_exception(px) where px is an exception_ptr for x. Basically, the packaged_task executes its task, {args}, like this:

```
~~~cpp
try {
    pr.set_value(f(args));    // Assume that the promise is called pr
}
catch(...) {
    pr.set_exception(current_exception());
}
~~~
```

A packaged_task offers a fairly conventional set of operations: