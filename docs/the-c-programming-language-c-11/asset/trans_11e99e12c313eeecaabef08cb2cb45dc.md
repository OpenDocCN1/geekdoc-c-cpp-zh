

```cpp
void producer()
{
    while(true) {
        Message m;
        if ... fill the message ...
        unique_lock<mutex> lck {mutex};     // protect operations
        mqueue.push(m);
        mcond.notify_one();                  // notify
    }                                          // release lock (at end of scope)
}
```

使用 `condition_variable` 支持多种优雅高效的共享形式，但可能相当棘手（§42.3.4）。

## 5.3.5 通信任务

标准库提供了一些设施，允许程序员在任务（可能并发执行的工作）的概念层面上进行操作，而不直接在线程和锁的较低层面上操作：

- [1] `future` 和 `promise` 用于从在单独线程上生成的任务中返回一个值
- [2] `packaged_task` 帮助启动任务并连接返回结果的机制
- [3] `async()` 以非常类似于调用函数的方式启动任务

这些设施位于 `<future>` 中。

### 5.3.5.1 future 和 promise

关于 `future` 和 `promise` 的重要点是，它们使得两个任务之间可以在不显式使用锁的情况下传递一个值；“系统”高效地实现了该传递。基本思想很简单：当一个任务想要将值传递给另一个任务时，它将值放入一个 `promise` 中。以某种方式，实现使该值出现在相应的 `future` 中，从中可以读取（通常由任务的启动者读取）。我们可以用图形表示：

![](img/998771956065977f4779cce408a47b13_134_0.png)

如果我们有一个名为 `fx` 的 `future<X>`，我们可以从中 `get()` 一个类型为 `X` 的值：

```cpp
X v = fx.get();   // if necessary, wait for the value to get computed
```

如果值尚未就绪，我们的线程会被阻塞直到值到达。如果无法计算该值，`get()` 可能会抛出异常（来自系统或从我们试图从中 `get()` 值的任务传输而来）。

`promise` 的主要目的是提供简单的“放入”操作（称为 `set_value()` 和 `set_exception()`）以匹配 `future` 的 `get()`。“future”和“promise”这两个名称具有历史渊源；请不要怪我。它们又是双关语的丰富来源。

如果你有一个 `promise` 并需要将类型为 `X` 的结果发送到一个 `future`，你可以做两件事之一：传递一个值或传递一个异常。例如：

```cpp
void f(promise<X>&& px)  // a task; place the result in px
{
    // ...
    try {
        X res;
        // ... compute a value for res ...
        px.set_value(res);
    }
    catch (...) {    // oops: couldn't compute res
        // pass the exception to the future's thread:
        px.set_exception(current_exception());
    }
}
```

`current_exception()` 指的是被捕获的异常（§30.4.1.2）。

要处理通过 `future` 传输的异常，`get()` 的调用者必须准备在某处捕获它。例如：

```cpp
void g(future<X>&& fx)      // a task: get the result from fx
{
    // ...
    try {
        X v = fx.get();   // if necessary, wait for the value to get computed
        // ... use v ...
    }
    catch (...) {         // oops: someone couldn't compute v
        // ... handle error ...
    }
}
```

### 5.3.5.2 packaged_task

如何将 `future` 放入需要结果的任务，并将相应的 `promise` 放入应该生成该结果的线程中？提供了 `packaged_task` 类型以简化设置与 `futures` 和 `promises` 连接并在线程上运行的任务。`packaged_task` 提供包装代码，以将任务的返回值或异常放入一个 `promise` 中（如 §5.3.5.1 所示的代码）。如果你通过调用 `get_future()` 请求它，`packaged_task` 将给你与其 `promise` 对应的 `future`。例如，我们可以设置两个任务，每个任务使用标准库 `accumulate()`（§3.4.2, §40.6）将 `vector<double>` 的一半元素相加：

```cpp
double accum(double* beg, double * end, double init)
{   // compute the sum of [beg:end) starting with the initial value init
    return accumulate(beg,end,init);
}
```

```cpp
double comp2(vector<double>& v)
{
    using Task_type = double(double*,double*,double);   // type of task

    packaged_task<Task_type> pt0 (accum);   // package the task (i.e., accum)
    packaged_task<Task_type> pt1 (accum);

    future<double> f0 (pt0.get_future());   // get hold of pt0's future
    future<double> f1 (pt1.get_future());   // get hold of pt1's future

    double* first = &v[0];
    thread t1 (move(pt0),first,first+v.size()/2,0);   // start a thread for pt0
    thread t2 (move(pt1),first+v.size()/2,first+v.size(),0);   // start a thread for pt1

    // ...

    return f0.get()+f1.get();   // get the results
}
```

`packaged_task` 模板将任务类型作为其模板参数（这里是 `Task_type`，`double(double*,double*,double)` 的别名），并将任务作为其构造函数参数（这里是 `accum`）。需要 `move()` 操作，因为 `packaged_task` 不能被复制。

请注意，此代码中没有显式提到锁：我们能够专注于要完成的任务，而不是用于管理其通信的机制。这两个任务将在单独的线程上运行，因此可能并行。

### 5.3.5.3 async()

本章我所遵循的思路是我认为最简单但仍然最强大的思路之一：将任务视为可能与其他任务并发运行的函数。这远非 C++ 标准库支持的唯一模型，但它适用于广泛的需求。更微妙和棘手的模型，例如依赖于共享内存的编程风格，可根据需要使用。

要启动可能异步运行的任务，我们可以使用 `async()`：

```cpp
double comp(vector<double>& v)
{   // spawn many tasks if v is large enough
    if (v.size()<10000) return accum(v.begin(),v.end(),0.0);

    auto v0 = &v[0];
    auto sz = v.size();
```

```cpp
auto f0 = async(accum,v,0+0+sz/4,0.0); // first quarter
auto f1 = async(accum,v,0+sz/4,v0+sz/2,0.0); // second quarter
auto f2 = async(accum,v,0+sz/2,v0+3*sz/4,0.0); // third quarter
auto f3 = async(accum,v,0+sz/4,3*v0+sz,0.0); // fourth quarter
}
return f0.get()+f1.get()+f2.get()+f3.get(); // collect and combine the results
```

基本上，`async()` 将函数调用的“调用部分”与“获取结果部分”分开，并将两者与任务的实际执行分开。使用 `async()`，你不必考虑线程和锁。相反，你只需从可能异步计算其结果的任务角度思考。有一个明显的限制：甚至不要考虑为需要锁定共享资源的任务使用 `async()`——使用 `async()` 时，你甚至不知道会使用多少个线程，因为这由 `async()` 根据调用时可用的系统资源来决定。例如，`async()` 在决定使用多少个线程之前，可能会检查是否有空闲内核（处理器）可用。

请注意，`async()` 不仅仅是专门用于提高性能的并行计算机制。例如，它还可以用于生成一个任务以获取用户信息，同时让“主程序”忙于其他事情（§42.4.6）。

## 5.4 小型实用组件

并非所有标准库组件都作为明显标记的设施的一部分出现，例如“容器”或“I/O”。本节给出了一些小型、广泛有用组件的示例：

- `clock` 和 `duration` 用于测量时间。
- 类型函数，例如 `iterator_traits` 和 `is_arithmetic`，用于获取有关类型的信息。
- `pair` 和 `tuple` 用于表示小型潜在异构值集合。

这里的要点是，一个函数或类型不必复杂或与大量其他函数和类型紧密耦合才能有用。此类库组件大多充当更强大的库设施（包括标准库的其他组件）的构建块。

### 5.4.1 时间

标准库提供了处理时间的设施。例如，以下是计时某事的基本方法：

```cpp
using namespace std::chrono; // see §35.2
auto t0 = high_resolution_clock::now();
do_work();
auto t1 = high_resolution_clock::now();
cout << duration_cast<milliseconds>(t1-t0).count() << " msec\n";
```

时钟返回一个时间点（time_point）。相减两个时间点得到一个时间段（duration）。各种时钟以各种时间单位给出结果（我使用的时钟以纳秒为单位），因此通常将时间段转换为已知单位是个好主意。这就是 duration_cast 的作用。

