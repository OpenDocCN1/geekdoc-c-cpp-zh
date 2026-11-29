
与 **wait_for_all()** 的实现一样，这个实现有一个缺陷：理想情况下，**wait_for_any()** 的调用者永远不应该仅仅为了发现没有任务完成而唤醒，并且当有一个任务完成时应该立即解除阻塞。这个简单实现只是近似于此。当 d 很大时，无用的唤醒不太可能，但意味着存在不必要地长时间等待的可能性。

**wait_for_all()** 和 **wait_for_any()** 函数是并发算法的有用构建块。我在 §42.4.6 中使用它们。

### 42.4.5 shared_future

**future** 的结果值只能读取一次：它会被移动。因此，如果你想重复读取值，或可能让多个读取者读取它，你必须复制它，然后读取副本。这就是 **shared_future** 所做的事情。每个可用的 **shared_future** 都通过从具有相同结果类型的 **future** 中移出值来直接或间接初始化。

| shared_future&lt;T&gt; (§iso,30.6.7) | |
| :--- | :--- |
| shared_future sf {}; | 默认构造函数：无共享状态；noexcept |
| shared_future sf (fu); | 构造函数：从 **future** fu 移动值；fu 不再具有状态；noexcept |
| shared_future sf (sf2); | 复制和移动构造函数；移动构造函数是 noexcept |
| ~shared_future() | 析构函数：释放共享状态（如果有） |
| sf=sf2 | 复制赋值 |
| sf=move(sf2) | 移动赋值；noexcept |
| x=sf.get() | sf 的值被复制到 x；如果 **fu** 中存储了异常，则抛出它 |
| sf.get() | 对于 **shared_future&lt;void&gt;**，类似 x=sf.get()，但不复制任何值 |
| sf.valid() | **sf** 是否具有共享状态？noexcept |
| sf.wait() | 阻塞直到值到达 |
| fs=sf.wait_for(d) | 阻塞直到值到达或等待 <b>持续时间</b> d；fs 指示值是否 <b>就绪</b>、是否发生 <b>超时</b>，或执行是否被 <b>延迟</b> |
| fs=sf.wait_until(tp) | 阻塞直到值到达或直到 <b>时间点</b> tp；fs 指示值是否 <b>就绪</b>、是否发生 <b>超时</b>，或执行是否被 <b>延迟</b> |

显然，**shared_future** 与 **future** 非常相似。关键区别在于，**shared_future** 将其值移动到一个可以重复读取和共享的位置。至于 **future&lt;T&gt;**，当 **shared_future&lt;T&gt;** 的值类型 T 是 **void** 或引用时，**get()** 适用特殊规则：

-   - **shared_future&lt;void&gt;::get()** 不返回值：它只是返回或抛出异常。
-   - **shared_future&lt;T&>::get()** 返回一个 **T&**。引用不是对象，因此库必须传递了其他东西，例如一个 **T**，而 **get()** 将其（转换回）为 **T&**。
-   - 当 T 不是引用时，**shared_future&lt;T>::get()** 返回一个 **const T&**。

### 42.4.6 `async()`

给定 `future` 和 `promise`（§42.4.1）以及 `packaged_task`（§42.4.3），我们可以编写简单任务，而无需过于担心 `threads`。有了这些，`thread` 只是你交给它运行任务的东西。然而，我们仍需考虑使用多少个 `threads`，以及任务最好在当前 `thread` 上运行还是在另一个 `thread` 上运行。这类决策可以委托给*线程启动器*，即一个决定是创建新 `thread`、回收旧 `thread`，还是简单地在当前 `thread` 上运行任务的函数。

| 异步任务启动器：`async<F,Args>()`（§iso.30.6.8） | |
| :--- | :--- |
| `fu=async(policy,f,args)` | 根据启动策略 `policy` 执行 `f(args)` |
| `fu=async(f,args)` | `fu=async(launch::async\|launch::deferred,f,args)` |

`async()` 函数基本上是一个复杂度未知的启动器的简单接口。调用 `async()` 返回一个 `future<R>`，其中 `R` 是其任务结果的类型。例如：

```cpp
double square(int i) { return i*i; }

future<double> fd = async(square,2);
double d = fd.get();
```

如果启动一个线程来执行 `square(2)`，我们可能有一种创纪录的缓慢方式来执行 2*2。使用 `auto` 可以简化记法：

```cpp
double square(int i) { return i*i; }

auto fd = async(square,2);
auto d = fd.get();
```

原则上，`async()` 的调用者可以提供大量信息，帮助 `async()` 的实现决定是否启动新 `thread`，而不是简单地在当前 `thread` 上执行任务。例如，我们很容易想象程序员想给启动器一个提示，说明任务可能运行多长时间。然而，目前只有两种策略是标准的：

| 启动策略：`launch` | |
| :--- | :--- |
| `async` | 执行任务，就像创建了一个新 `thread` 来执行它一样 |
| `deferred` | 在任务的 `future` 的 `get()` 处执行任务 |

注意*仿佛*。在是否启动新 `thread` 方面，启动器有广泛的自由裁量权。例如，由于默认策略是 `async|deferred`（`async` 或 `deferred`），不难想象某个 `async()` 决定对 `async(square,2)` 使用 `deferred`，从而执行简化为 `fd.get()` 调用 `square(2)`。我甚至能想象优化器将整个代码片段简化为：

```cpp
double d = 4;
```

然而，我们不应期望 `async()` 的实现会针对这种微不足道的示例进行优化。实现者的努力最好花在现实示例上，在这些示例中任务执行大量计算，因此可以合理考虑在新 `thread` 或“回收的” `thread` 上启动。

我所说的“回收线程”是指线程集合（线程池）中的一个线程，async() 可以创建一次并反复使用它来执行各种任务。根据系统线程的实现，这可以大幅降低在线程上执行任务的成本。如果线程被回收，启动器必须注意，任务不能看到在该线程上执行的先前任务遗留的状态，并且任务不能将其栈或 thread_local 数据（§4.2.2）的指针存储在非局部存储中。可以想象，此类数据可能被用于安全违规。

async() 的一个简单而现实的使用是派生一个任务来收集用户输入：

```cpp
void user()
{
    auto handle = async([]{ return input_interaction_manager(); });
    // ...
    auto input = handle.get();
    // ...
}
```

这样的任务通常需要调用者的一些数据。我使用 lambda 是为了明显表明我可以传递参数或允许访问局部变量。使用 lambda 指定任务时，要小心按引用捕获局部变量。这可能导致数据竞争，或两个线程访问同一栈帧时产生不幸的缓存访问模式。还要注意，使用 this（§11.4.3.3）捕获对象的成员意味着对象的成员是间接访问的（通过 this），而不是复制的，因此除非你确保不是这样，否则对象可能受到数据竞争的影响。如果有疑问，就复制（按值传递或捕获）。[§4.2.4]。

我们通常能够“晚”选择调度策略并按需更改它，这一点很重要。例如，我可能会在初始调试时使用 launch::deferred。这将消除与并发相关的错误，直到我消除了顺序错误。此外，我通常可以回到 launch::deferred 来确定错误是否真的与并发有关。

随着时间推移，可能会提供更多启动策略，也许某些系统提供的启动策略比其他系统更好。在这种情况下，我或许可以通过局部更改启动策略来提高代码性能，而不是重新处理程序逻辑的微妙细节。这再次是基于任务模型的本质简单性所产生的影响（§42.4）。

将 launch::async|launch::deferred 作为默认启动策略可能是一个实际问题。基本上，它与其说是默认值，不如说是缺少设计决策。实现可能会决定“无并发”是个好主意，并始终使用 launch::deferred。如果你对并发的实验结果显示与单线程执行惊人地相似，请尝试明确指定启动策略。

### 42.4.7 并行 find() 示例

find() 对序列进行线性搜索。想象一下拥有数百万个不容易排序的项目，因此 find() 是查找某物的正确算法。这可能很慢，因此与其从开头开始搜索一次直到结尾，我们不妨启动 100 个 find()，每个处理数据的百分之一。

首先，我们将数据表示为 Record 的 vector：
```cpp
extern vector<Record> goods; // data to be searched
```
