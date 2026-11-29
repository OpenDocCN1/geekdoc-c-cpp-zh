
## shared_future<T> (§iso.30.6.7)

```cpp
shared_future sf {};
```
默认构造函数：无共享状态；noexcept

```cpp
shared_future sf {fu};
```
构造函数：从 future `fu` 移动值；`fu` 不再具有状态；noexcept

```cpp
shared_future sf {sf2};
```
复制和移动构造函数；移动构造函数是 noexcept

```cpp
sf.~shared_future()
```
析构函数：释放共享状态（如果有）

```cpp
sf = sf2
```
复制赋值

```cpp
sf = move(sf2)
```
移动赋值；noexcept

```cpp
x = sf.get()
```
`sf` 的值被复制到 `x`；如果 `fu` 中存储了异常，则抛出它。`sf.get()`

对于 `shared_future<void>`：类似 `x = sf.get()`，但不复制任何值。

```cpp
sf.valid()
```
`sf` 是否有共享状态？noexcept

```cpp
sf.wait()
```
阻塞直到值到达。

```cpp
fs = sf.wait_for(d)
```
阻塞直到值到达或持续 `d` 的时长；`fs` 指示值是否就绪、是否发生超时，或执行是否被延迟。

```cpp
fs = sf.wait_until(tp)
```
阻塞直到值到达或直到 `time_point` `tp`；`fs` 指示值是否就绪、是否发生超时，或执行是否被延迟。

显然，`shared_future` 与 `future` 非常相似。关键区别在于，`shared_future` 会将其值移动到一个可以重复读取和共享的位置。至于 `future<T>`，当 `shared_future<T>` 的值类型 `T` 是 void 或引用时，`get()` 适用特殊规则：

- `shared_future<void>::get()` 不返回值：它只是返回或抛出异常。
- `shared_future<T&>::get()` 返回一个 `T&`。引用不是对象，因此库必须传递了其他东西，例如 `T*`，而 `get()` 将其（重新）转换为 `T&`。
- 当 `T` 不是引用时，`shared_future<T>::get()` 返回一个 `const T&`。

除非返回的对象是引用，否则它是 `const`，因此可以无需同步地从多个线程安全访问。如果返回的对象是非 const 引用，则需要某种形式的互斥来避免对被引用对象的数据竞争。

## 42.4.6 async()

给定 `future` 和 `promise`（§42.4.1）以及 `packaged_task`（§42.4.3），我们可以编写简单任务而无需过多担心线程。有了这些，线程不过是你交给它运行任务的东西。

然而，我们仍需考虑使用多少线程，以及任务最好在当前线程还是另一个线程上运行。这类决策可以委托给线程启动器，即一个决定是创建新线程、回收旧线程，还是简单地在当前线程上运行任务的函数。

### 异步任务启动器：async<F,Args>() (§iso.30.6.8)

```cpp
fu = async(policy, f, args)
```
根据启动策略 `policy` 执行 `f(args)`。

```cpp
fu = async(f, args)
fu = async(launch::async | launch::deferred, f, args)
```

`async()` 函数基本上是一个简单接口，指向一个复杂度未知的启动器。调用 `async()` 返回一个 `future<R>`，其中 `R` 是其任务结果的类型。例如：

```cpp
double square(int i) { return i * i; }
future<double> fd = async(square, 2);
double d = fd.get();
```

如果启动一个线程来执行 `square(2)`，我们可能有一种非常缓慢的方式来执行 `2 * 2`。使用 `auto` 可以简化记法：

```cpp
double square(int i) { return i * i; }
auto fd = async(square, 2);
auto d = fd.get();
```

原则上，`async()` 的调用者可以提供大量信息，帮助 `async()` 的实现决定是否启动新线程，而不是简单地在当前线程上执行任务。例如，我们可以很容易想象程序员想给启动器一个提示，说明任务可能运行多长时间。然而，目前只有两种策略是标准的：

### 启动策略：launch

- **async**
  如同创建了一个新线程来执行任务那样执行该任务。
- **deferred**
  在该任务 future 的 `get()` 处执行任务。

注意*如同*。启动器在是否启动新线程方面拥有很大的自由裁量权。例如，由于默认策略是 `async|deferred`（`async` 或 `deferred`），不难想象某个 `async()` 决定对 `async(square, 2)` 使用 `deferred`，从而使执行简化为 `fd.get()` 调用 `square(2)`。我甚至能想象一个优化器将整个代码片段简化为：

```cpp
double d = 4;
```

然而，我们不应期望 `async()` 的实现会针对如此琐碎的示例进行优化。实现者的努力更适合花在现实示例上，其中任务执行大量计算，以至于在新线程或“回收”线程上启动可以被合理地考虑。

### 线程与任务

所谓“回收线程”，我指的是线程集合（线程池）中的一个线程，`async()` 可以创建一次并反复使用它来执行各种任务。根据系统线程的实现，这可以大幅降低在线程上执行任务的成本。如果线程被回收，启动器必须注意，任务不能看到在该线程上执行的先前任务遗留的状态，并且任务不能将其栈或 `thread_local` 数据（§42.2.8）的指针存储在非局部存储中。可以想象，此类数据可能被用于安全违规。

一个简单而现实的 `async()` 用法是生成一个任务来收集用户输入：

```cpp
void user()
{
    auto handle = async([](){ return input_interaction_manager(); });
    // ...
    auto input = handle.get();
    // ...
}
```

这样的任务通常需要调用者的一些数据。我使用 lambda 是为了清楚地表明我可以传递参数或允许访问局部变量。使用 lambda 指定任务时，注意不要按引用捕获局部变量。这可能导致数据竞争，或者两个线程访问同一栈帧时产生不理想的缓存访问模式。另外，注意使用 `[this]`（§11.4.3.3）捕获对象的成员意味着对象的成员是间接访问的（通过 `this`），而不是被复制的，因此除非你确保不会发生数据竞争，否则该对象可能受到数据竞争影响。如果有疑问，就复制（按值传递或捕获，`[=`]）。

通常重要的是，我们能够“晚”选择调度策略，并根据需要更改它。例如，我可能在初始调试时使用 `launch::deferred`。这将消除与并发相关的错误，直到我消除了顺序错误。此外，我通常可以回到 `launch::deferred` 来确定某个错误是否真的与并发有关。

随着时间推移，可能会有更多启动策略可用，也许某些系统比其他系统提供更好的启动策略。在这种情况下，我或许可以通过局部更改启动策略来提高代码性能，而不是重新处理程序逻辑的微妙细节。

这再次是基于任务模型的根本简单性所产生的效果（§42.4）。

将 `launch::async|launch::deferred` 作为默认启动策略可能是一个实际问题。基本上，它与其说是一个默认值，不如说是一个缺失的设计决策。某个实现可能认为“无并发”是个好主意，并始终使用 `launch::deferred`。如果你对并发的实验结果显示与单线程执行惊人地相似，请尝试明确指定启动策略。

## 42.4.7 并行 find() 示例

`find()` 对序列进行线性搜索。设想有数百万个不容易排序的项目，以至于 `find()` 是查找某物的合适算法。这可能很慢，因此与其从开头开始搜索一次直到结尾，我们不妨启动 100 个 `find()`，每个处理百分之一的数据。

首先，我们将数据表示为 Record 的 vector：

```cpp
extern vector<Record> goods; // data to be searched
```

单个（顺序）任务只是使用标准库的 `find_if()`：

```cpp
template<typename Pred>
Record* find_rec(vector<Record>& vr, int first, int last, Pred pr)
{
    vector<Record>::iterator p =
        std::find_if(vr.begin() + first, vr.begin() + last, pr);
    if (p == vr.begin() + last)
        return nullptr; // at end: no record found
    return &*p; // found: return a pointer to the element
}
```

不幸的是，我们必须决定并行的“粒度”。也就是说，我们需要指定要顺序搜索的记录数量。

```cpp
const int grain = 50000; // number of records for a linear search
```

