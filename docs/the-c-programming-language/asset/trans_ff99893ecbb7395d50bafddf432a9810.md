
```cpp
packaged_task<int> pt1 {f};        // store f in pt1
packaged_task<int> pt2 {f};        // store f in pt2

pt1(1);                            // let pt1 call f(1);
pt2(0);                            // let pt2 call f(0);
```

到目前为止，似乎什么都没有发生。特别是，我们没有看到由 `f(0)` 触发的异常。实际上，`pt1(1)` 对附加到 `pt1` 的 promise 执行了 `set_value(1)`，而 `pt2(0)` 对附加到 `pt2` 的 promise 执行了 `set_exception(px)`；该 `px` 是指向 `runtime_error("f(0)")` 的 `exception_ptr`。

稍后，我们可以尝试获取结果。`get_future()` 操作用于取得一个 `future`，打包任务会将其任务的结果存入该 `future` 中。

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

输出为：

```cpp
1
exception: f(0)
```

我们只需编写以下内容，就能获得完全相同的效果：

```cpp
try {
    cout << f(1) << '\n';    // will print
    cout << f(0) << '\n';    // will throw
}
catch (exception& e) {
    cout << "exception: " << e.what() << '\n';
}
```

要点在于，即使任务的调用（这里是 `f`）和 `get()` 的调用位于不同的 `threads` 中，`packaged_task` 版本的行为也完全与使用普通函数调用的版本一样。我们可以专注于指定任务，而不必考虑 `threads` 和 `locks`。

我们可以移动 `future`、`packaged_task`，或两者都移动。最终，`packaged_task` 被调用，其任务将结果存入 `future`，而无需知道是哪个 `thread` 执行了它，也无需知道哪个 `thread` 将接收结果。这既简单又通用。

考虑一个处理一系列请求的 `thread`。它可能是一个 GUI `thread`、一个拥有某块专用硬件访问权的 `thread`，或者实际上任何通过队列串行化资源访问的服务器。我们可以将这样的服务实现为一个消息队列（§42.3.4），也可以传入要执行的任务：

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

服务器线程会从 **服务器** 队列中取出 **打包任务**，并以某种合适的顺序执行它们。通常，任务会从调用上下文中携带数据。

这些任务的编写方式本质上与普通的函数、函数对象和 lambda 一样。服务器调用这些任务的方式也本质上与调用普通的（回调）函数一样。实际上，对服务器而言，**打包任务** 比普通函数更容易使用，因为它们的异常处理已经被处理好了。

## 42.4.4 future

**future** 是共享状态（§42.4.1）的句柄。任务可以从这里取回由 **promise**（§42.4.2）存入的结果。

future<T>（续）（§30.6.6）

| **future<T>（§iso.30.6.6）（续）** | |
|---|---|
| `future fu {};` | 默认构造函数：无共享状态；noexcept |
| `future fu {fu2};` | 移动构造函数：**fu** 获取 **fu2** 的共享状态（如果有）；**fu2** 不再拥有共享状态；noexcept |
| `fu.~future()` | 析构函数：释放共享状态（如果有） |
| `fu=move(fu2)` | 移动赋值：**fu** 获取 **fu2** 的共享状态（如果有）；**fu2** 不再拥有共享状态；释放 **fu** 的旧共享状态（如果有） |
| `sf= fu.share()` | 将 fu 的值移动到 `shared_future` sf 中；fu 不再拥有共享状态 |
| `x= fu.get()` | fu 的值被移动到 x 中；如果 fu 中存储了异常，则抛出它；fu 不再拥有共享状态；不要尝试两次 `get()` |
| `fu.get()` | 对于 `future<void>`：类似 x=fu.get()，但不移动任何值 |
| `fu.valid()` | fu 有效吗？也就是说，fu 是否拥有共享状态？Noexcept |
| `fu.wait()` | 阻塞直到值到达 |
| `fs= fu.wait_for(d)` | 阻塞直到值到达或持续时长 d；fs 指示值是否 `ready`、是否发生 `timeout`，或执行是否被 `deferred` |
| `fs= fu.wait_until(tp)` | 阻塞直到值到达或直到时间点 tp；fs 指示值是否 `ready`、是否发生 `timeout`，或执行是否被 `deferred` |

future 持有一个唯一的值，并且不提供复制操作。

该值（如果有）会从 future 中移出。因此 get() 只能调用一次。如果你可能需要多次读取结果（例如由不同任务读取），请使用 shared_future（§42.4.5）。

如果你尝试两次 get()，其行为是未定义的。事实上，对于一个无效的 future，如果你尝试执行除第一次 get()、valid() 或析构函数之外的任何操作，其行为也是未定义的。在这种情况下，标准“鼓励”实现抛出带有错误条件 future_error::no_state 的 future_error。

如果 future<T> 的值类型 T 是 void 或引用，则 get() 适用特殊规则：

- future<void>::get() 不返回值；它只是返回或抛出异常；
- future<T&>::get() 返回一个 T&。引用不是对象，因此库必须传递了其他东西，例如 T*，而 get() 会将其（转换）回 T&。

可以通过调用 wait_for() 和 wait_until() 来观察 future 的状态：

| enum class future_status | |
|---|---|
| `ready` | future 有一个值 |
| `timeout` | 操作超时 |
| `deferred` | future 的任务的执行被推迟到一次 `get()` 时 |

对 future 进行操作时可能出现的错误有：

| | future_errors: future_errc |
|---|---|
| `broken_promise` | promise 在提供值之前放弃了状态 |
| `future_already_retrieved` | 对 future 进行第二次 get() |
| `promise_already_satisfied` | 对 promise() 进行第二次 set_value() 或 set_exception() |
| `no_state` | 某操作试图在该状态创建之前访问 promise 的共享状态（例如 get_future() 或 set_value()） |

此外，对 shared_future<T>::get() 的 T 值进行操作时可能会抛出异常（例如，不寻常的移动操作）。

查看 future<T> 表时，我发现我缺少两个有用的函数：

- wait_for_all(args)：等待 args 中的每个 future 都有值。
- wait_for_any(args)：等待 args 中有一个 future 有值。

我可以很容易地实现一个 `wait_for_all()` 版本：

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

这用起来足够简单，但它有一个缺陷：如果我等待十个 **futures**，我的 **thread** 就有被阻塞十次的风险。理想情况下，我的 **thread** 最多只应被阻塞和解除阻塞一次。然而，对于许多用途而言，这个 `wait_for_all()` 实现已经足够好：如果某些任务是长时间运行的，额外的等待不会显著。另一方面，如果所有任务都很短，它们在第一次等待后很可能已经完成。

`wait_for_any()` 的实现更棘手。首先，我们需要一种检查 **future** 是否就绪的方法。令人惊讶的是，这是通过使用 **`wait_for()`** 来完成的。例如：

```cpp
future_status s = fu.wait_for(seconds(0));
```

使用 **`wait_for(seconds(0))`** 来获取 **future** 的状态并不明显，但 **`wait_for()`** 会告诉我们它为何恢复，并且它在挂起之前会测试是否就绪。常见的情况是（但不幸的是并不保证）**`wait_for(seconds(0))`** 会立即返回，而不是尝试挂起零时间。

有了 `wait_for()`，我们就可以编写：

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

我决定在我的用途中把 **`deferred`** 任务（§42.4.6）视为错误。

注意对 **`valid()`** 的检查。在无效的 **future** 上尝试 **`wait_for()`**（例如，在已经执行过 **`get()`** 的 **future** 上）会导致难以发现的错误。最好的情况也只是希望抛出一个（可能令人惊讶的）异常。
