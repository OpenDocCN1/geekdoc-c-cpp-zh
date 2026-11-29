
The roughly equivalent modification to put() would be to wait for the consumer to make inroads into a long queue, but not for too long a time:

```
template<typename T>
void Sync_queue::put(T val, steady_clock::duration d, int n)
{
    unique_lock<mutex> lck(mtx);
    bool not_full = cond.wait_for(lck,d,[this]{ return q.size()<n; });
    if (not_full) {
        q.push_back(val);
        cond.notify_one();
    }
    else
        cond.notify_all();
    throw system_error("Sync_queue::put() timeout");
}
```

For put(), the alternative of returning a bool to encourage the producer to always explicitly handle both cases seems more attractive than for get(). However, to avoid getting into a discussion of how best to handle overflow, I again chose to signal a failure by throwing an exception.

I chose to notify_all() if the queue was full. Maybe, some consumer needs a nudge to continue. The choice between notify_all() and notify_one() depends on the behavior of the application and is not always obvious. Notifying just one thread serializes access to the queue and could therefore minimize throughput when there are several potential consumers. On the other hand, notifying all waiting threads may wake up several threads, causing contention on the mutex and possibly having threads repeatedly waking up just to find the queue empty (emptied by other threads). I fall back on the old rule: Don't trust your intuition; measure.

## 42.3.4.1 condition_variable_any

| condition_variable_any (§iso.30.5.2) |
| Lock can be any lockable object with the operations required |
| ... like condition_variable ... |

## 42.4 Task-Based Concurrency

So far, this chapter focused on the mechanisms for running concurrent tasks: the focus was on threads, avoiding race conditions, and synchronizing threads. For many concurrent tasks, I find this focus on mechanisms distracting from the real task (sic!) of specifying concurrent tasks. This section focuses on specifying a simple kind of task: a task that does one thing given arguments and produces one result.

To support this task-based model of concurrency, the standard library offers:

| Task Support (§iso.30.6.1) | |
| :--- | |
| `packaged_task<F>` | Package a callable object of type `F` to be run as a task |
| `promise<T>` | A type of object to which to put one result of type `T` |
| `future<T>` | A type of object from which to move one result of type `T` |
| `shared_future<T>` | A `future` from which to read a result of type `T` several times |
| `x=async(policy,f,args)` | Launch (`args`) to be executed according to `policy` |
| `x=async(f,args)` | Launch with the default policy: |
| `x=async(launch::async|launch::deferred,f,args)` | |

The presentation of these facilities exposes many details that rarely need to bother an application writer. Please keep in mind the fundamental simplicity of the task model. Most of the more complicated details support rare uses, such as hiding uses of the messier threads-and-locks level.

The standard library task support is just one example of what can be done to support task-based concurrency. Often, we would like to provide a lot of small tasks and let “the system” worry about how to map their execution onto hardware resources and how to keep them out of problems with data races, spurious wake-ups, excessive waits, etc.

The importance of these facilities is their simplicity to a programmer. In a sequential program, we usually write something like:

```
res = task(args); // perform a task given arguments and get the result
```

The concurrent version becomes:

```
auto handle = async(task,args); // perform a task given arguments
... // do something else ...
res = handle.get(); // get the result
```

Sometimes, we lose sight of the value of simplicity as we consider alternatives, details, performance, and tradeoffs. By default, use the simplest technique and reserve the more complex solutions for where you know that they are really worthwhile.

### 42.4.1 future and promise

As mentioned in §5.3.5, communication between tasks is handled by a `future`/`promise` pair. A task puts its result into a `promise`, and a task that needs the result retrieves the result from the corresponding `future`:

![](img/998771956065977f4779cce408a47b13_1250_0.png)

The “value” in this diagram is technically known as the _shared state_ (§iso.30.6.4). In addition to the return value or exception, it contains the information needed for two threads to safely exchange the information. At a minimum, a shared state must be able to hold:

- A value of the appropriate type or an exception. For a future “returning void” the value is nothing.
- A ready bit to indicate whether a value or exception is ready to be extracted by a future.
- The task to be executed when a get() is called for a future for a task launched by async() with the launch policy deferred (§42.4.6).
- A use count, so that the shared state can be destroyed when and only when its last potential user relinquishes access. In particular, if a stored value is of a class with a destructor, its destructor is called when the use count goes to zero.
- Some mutual exclusion data to enable unblocking of any thread that might be waiting (e.g., a condition_variable).

An implementation can take actions on a shared state:

- Construct: Possibly using a user-supplied allocator.
- Make ready: Set the “ready bit” and unblock any waiting threads.
- Release: Decrease the use count and destroy the shared state if this was the last user.
- Abandon: If it becomes impossible for a value or exception to be put into the shared state by a promise (e.g., because the promise is destroyed), a future_error exception with the error condition broken_promise is stored in the shared state and the shared state is made ready.

### 42.4.2 promise

A promise is the handle to a shared state (§42.4.1). It is where a task can deposit its result to be retrieved through a future (§42.4.4).

| promise<T> (iso.30.6.5) | |
|---|---|
| `promise pr ();` | Default constructor: pr has a shared state that is not yet ready |
| `promise pr (allocator_arg_t, a);` | Construct pr: use allocator a to construct a shared state that is not yet ready |
| `promise pr (pr2);` | Move constructor: pr gets pr2’s state; pr2 no longer has a shared state; noexcept |
| `~promise()` | Destructor: abandon the shared state; make the result a broken_promise exception. |
| `pr2 = move(pr)` | Move assignment: pr2 gets pr’s state; pr no longer has a shared state; noexcept |
| `pr.swap(pr2)` | Exchange the values of pr and pr2; noexcept |
| `fu = pr.get_future()` | fu is the future corresponding to pr |
| `pr.set_value(x)` | The result of the task is the value x |
| `pr.set_value()` | Set the result of the task for a void future |
| `pr.set_exception(p)` | The result of the task is the exception pointed to by p; p is an exception_ptr |
| `pr.set_value_at_thread_exit(x)` | The result of the task is the value x; don't make the result ready until thread exit |
| `pr.set_exception_at_thread_exit(p)` | The result of the task is the exception pointed to by p; p is an exception_ptr; don't make the result ready until thread exit |
| `swap(pr, pr2)` | `pr.swap(pr2);` noexcept |

There are no copy operations for a promise.

A set function throws future_error if a value or exception is already set.

It is only possible to transmit a single result value through a promise. That may seem restrictive, but remember that the value is moved into and out of the shared state, rather than copied, so that we can cheaply pass a collection of objects. For example:

```
promise<map<string,int>> pr;
map<string,int> m;
... // fill m with a million<string,int> pairs ...
pr.set_value(m);
```

A task may then extract that map from a corresponding future at essentially zero cost.

### 42.4.3 packaged_task

A packaged_task holds a task and a future/promise pair.

![](img/998771956065977f4779cce408a47b13_1252_0.png)

We pass a task (a function or a function object) that we want executed to a packaged_task. When our task executes a return x, it causes a set_value(x) on the packaged_task's promise. Similarly, a throw x causes a set_exception(px) where px is an exception_ptr for x. Basically, the packaged_task executes its task, f(args), like this:

```
try {
    pr.set_value((args)); // assume that the promise is called pr
}
catch(...) {
    pr.set_exception(current_exception());
}
```

A packaged_task offers a fairly conventional set of operations:
