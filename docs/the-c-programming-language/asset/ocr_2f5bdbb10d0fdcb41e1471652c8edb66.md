# ## 42.4.6 `async()`

Given `future` and `promise` (§42.4.1) and `packaged_task` (§42.4.3), we can write simple tasks without worrying too much about `threads`. Given those, a `thread` is just something you give a task to run. However, we still need to consider how many `threads` to use and whether a task is best run on the current `thread` or on another. Such decisions can be delegated to a *thread launcher*, that is, a function that decides whether to create a new `thread`, to recycle an old `thread`, or simply run the task on the current `thread`.

| Asynchronous Task Launcher: `async<F,Args>()` (§iso.30.6.8) | |
| --- | --- |
| `fu=async(policy,f,args)` | Execute `f(args)` according to launch policy `policy` |
| `fu=async(f,args)` | `fu=async(launch::async\|launch::deferred,f,args)` |

The `async()` function is basically a simple interface to a launcher of unknown sophistication. A call of `async()` returns a `future<R>` where `R` is the type of its task's result. For example:

```
double square(int i) { return i*i; }

future<double> fd = async(square,2);
double d = fd.get();
```

If a thread is launched to execute `square(2)`, we may have a record slow way of executing 2*2. The notation can be simplified by the use of `auto`:

```
double square(int i) { return i*i; }

auto fd = async(square,2);
auto d = fd.get();
```

In principle, a caller of `async()` could provide a huge variety of information to help the implementation of `async()` decide whether to launch a new `thread`, rather than simply executing the task on the current `thread`. For example, we can easily imagine a programmer wanting to give the launcher a hint about how long a task is likely to run. However, only two policies are currently standard:

| Launch Policies: `launch` | |
| --- | --- |
| `async` | Execute the task as if a new `thread` was created to do so |
| `deferred` | Execute the task at the point of a `get()` for the task's `future` |

Note the *as if*. The launcher has wide discretionary powers when it comes to launching a new `thread` or not. For example, since the default policy is `async|deferred` (`async` or `deferred`), it is not too fanciful to imagine an `async()` that decided to use `deferred` for `async(square,2)`, so that the execution reduced to `fd.get()` calling `square(2)`. I could even imagine an optimizer reducing that whole code fragment to

```
double d = 4;
```

However, we should not expect an implementation of `async()` to be optimized for such trivial examples. Implementer efforts are better spent on realistic examples where the task performs a significant amount of computation so that launching on a new or “recycled” `thread` could be reasonably considered.