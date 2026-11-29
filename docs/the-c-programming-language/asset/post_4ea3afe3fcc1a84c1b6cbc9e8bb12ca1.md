
```cpp
packaged_task<int> pt1 {f};        // store f in pt1
packaged_task<int> pt2 {f};        // store f in pt2

pt1(1);                            // let pt1 call f(1);
pt2(0);                            // let pt2 call f(0);
```

So far, nothing appears to have happened. In particular, we don't see the exception triggered by `f(0)`. In fact, `pt1(1)` did a `set_value(1)` on the promise attached to `pt1`, and `pt2(0)` did a `set_exception(px)` on the promise attached to `pt2`; that `px` is an `exception_ptr` to a `runtime_error("f(0)")`.

Later, we can try to retrieve the results. The `get_future()` operation is used to get hold of the `future` into which the packaged task will deposit the result of its task.

```cpp
auto v1 = pt1.get_future();
auto v2 = pt2.get_future();
```

```cpp
try {
    cout << v1.get() << '\n';    // will print
    cout << v2.get() << '\n';    // will throw
}
catch (exception& e) {
    cout << "exception: " << e.what() << '\n';
}
```

The output is:

```cpp
1
exception: f(0)
```

We could have gotten exactly the same effect by simply writing:

```cpp
try {
    cout << f(1) << '\n';    // will print
    cout << f(0) << '\n';    // will throw
}
catch (exception& e) {
    cout << "exception: " << e.what() << '\n';
}
```

The point is that the `packaged_task` version works exactly like the version using ordinary function calls even when the calls of the task (here `f`) and the calls of the `get()`s are in different `threads`. We can concentrate on specifying the tasks, rather than thinking about `threads` and `locks`.

We can move the `future`, the `packaged_task`, or both around. Eventually, the `packaged_task` is invoked and its task deposits its result in the `future` without having to know either which `thread` executed it or which `thread` will receive the result. This is simple and general.

Consider a `thread` that processes a series of requests. It could be a GUI `thread`, a `thread` owning access to a piece of specialized hardware, or indeed any server that serializes access to a resource through a queue. We can implement such a service as a queue of messages (§42.3.4), or we could pass tasks to be executed:

```cpp
using Res = /* result type for server */;
using Args = /* argument types for server */;

using PTT = Res(Args);

Sync_queue<packaged_task<PTT>> server;

Res f(Args);                              // function: do something
struct G {
    Res operator()(Args);                 // function object: do something
    // ...
};
auto h = [](Args a) { /* do something */ };    // lambda

packaged_task<PTT> job1(f);
packaged_task<PTT> job2(G{});
packaged_task<PTT> job3(h);

auto f1 = job1.get_future();
auto f2 = job2.get_future();
auto f3 = job3.get_future();

server.put(move(job1));
server.put(move(job2));
server.put(move(job3));

auto r1 = f1.get();
auto r2 = f2.get();
auto r3 = f3.get();
```

The server thread would take the **packaged tasks** from the **server** queue and execute them in some suitable order. Typically, the tasks would carry data with them from the calling context.

The tasks are written essentially like ordinary functions, function objects, and lambdas. The server calls the tasks essentially like ordinary (callback) functions. The **packaged tasks** are actually easier for the server to use than ordinary functions because the handling of their exceptions has been taken care of.

## 42.4.4 future

A **future** is a handle to a shared state (§42.4.1). It is where a task can retrieve a result deposited by a **promise** (§42.4.2).

future<T> (continued) (§30.6.6)

| **future<T> (§iso.30.6.6) (continues)** | |
|---|---|
| `future fu {};` | Default constructor: no shared state; noexcept |
| `future fu {fu2};` | Move constructor: **fu** gets **fu2**'s shared state, if any; **fu2** no longer has a shared state; noexcept |
| `fu.~future()` | Destructor: release the shared state, if any |
| `fu=move(fu2)` | Move assignment: **fu** gets **fu2**'s shared state, if any; **fu2** no longer has a shared state; release **fu**'s old shared state, if any |
| `sf= fu.share()` | Move fu’s value into a `shared_future` sf; fu no longer has a shared state |
| `x= fu.get()` | fu’s value is moved into x; if an exception was stored in fu, throw it; fu no longer has a shared state; don’t try to `get()` twice |
| `fu.get()` | For `future<void>`: like x=fu.get(), but don’t move any value |
| `fu.valid()` | Is fu valid? That is, does fu have a shared state? Noexcept |
| `fu.wait()` | Block until a value arrives |
| `fs= fu.wait_for(d)` | Block until a value arrives or for a duration d; fs tells if a value is `ready`, a `timeout` occurred, or execution was `deferred` |
| `fs= fu.wait_until(tp)` | Block until a value arrives or until a time_point tp; fs tells if a value is `ready`, a `timeout` occurred, or execution was `deferred` |

A future holds a unique value and offers no copy operations.

The value, if any, is moved out of a future. So get() can only be called once. If you potentially need to read a result several times (e.g., by different tasks), use a shared_future (§42.4.5).

It is undefined what happens if you try to get() twice. In fact, it is undefined what happens if you try to do any operation except a first get(), a valid(), or a destructor on a future that is not valid(). The standard “encourages” an implementation to throw a future_error with the error condition future_error::no_state in such cases.

If a future<T>’s value type, T, is void or a reference, special rules apply for get():

- future<void>::get() doesn’t return a value; it just returns or throws an exception;
- future<T&>::get() returns a T&. A reference isn’t an object, so the library must have transmitted something else, such as a T*, and get() converts that (back) into a T&.

The status of a future can be observed by calling wait_for() and wait_until():

| enum class future_status | |
|---|---|
| `ready` | The future has a value |
| `timeout` | The operation timed out |
| `deferred` | The execution of the future’s task is deferred until a `get()` |

The possible errors from operations on futures are:

| | future_errors: future_errc |
|---|---|
| `broken_promise` | A promise abandoned the state before supplying a value |
| `future_already_retrieved` | A second get() on a future |
| `promise_already_satisfied` | A second set_value() or set_exception() on a promise() |
| `no_state` | An operation tried to access a promise’s shared state before that state was created (e.g., get_future() or set_value()) |

In addition, an operation on the T value of shared_future<T>::get() could possibly throw (e.g., an unusual move operation).

Looking at the future<T> table, I find that I miss two useful functions:

- wait_for_all(args): Wait until every future in args has a value.
- wait_for_any(args): Wait until one future in args has a value.

I can easily implement a version of `wait_for_all()`:

```cpp
template<typename T>
vector<T> wait_for_all(vector<future<T>>& vf)
{
    vector<T> res;
    for (auto& fu : vf)
        res.push_back(fu.get());
    return res;
}
```

That’s easy enough to use, but it has a flaw: if I wait for ten **futures**, I risk my **thread** getting blocked ten times. Ideally, my **thread** would be blocked and unblocked at most once. However, for many uses, this `wait_for_all()` implementation is good enough: if some of the tasks are long-running, the extra waits will not be significant. On the other hand, if all tasks are short, they will most likely have finished after the first wait.

An implementation of `wait_for_any()` is trickier. First we need a way of checking if a **future** is ready. Surprisingly, that is done by using **`wait_for()`**. For example:

```cpp
future_status s = fu.wait_for(seconds(0));
```

Using **`wait_for(seconds(0))`** to get the status of a **future** is not obvious, but **`wait_for()`** will tell us why it resumed, and it tests for ready before suspending. It is common, but unfortunately not guaranteed, that **`wait_for(seconds(0))`** returns immediately rather than trying to suspend for zero time.

Given `wait_for()`, we can write:

```cpp
template<typename T>
int wait_for_any(vector<future<T>>& vf, steady_clock::duration d)
    // return index of ready future
    // if no future is ready, wait for d before trying again
{
    while(true) {
        for (int i=0; i!=vf.size(); ++i) {
            if (!vf[i].valid()) continue;
            switch (vf[i].wait_for(seconds(0))) {
            case future_status::ready:
                return i;
            case future_status::timeout:
                break;
            case future_status::deferred:
                throw runtime_error("wait_for_all(): deferred future");
            }
        }
        this_thread::sleep_for(d);
    }
}
```

I decided to consider a **`deferred`** task (§42.4.6) an error for my uses.

Note the check for **`valid()`**. Trying **`wait_for()`** on an invalid **future** (e.g., a **future** on which you have already done a **`get()`**) will cause a hard-to-find error. At best, you can hope for a (probably surprising) exception being thrown.
