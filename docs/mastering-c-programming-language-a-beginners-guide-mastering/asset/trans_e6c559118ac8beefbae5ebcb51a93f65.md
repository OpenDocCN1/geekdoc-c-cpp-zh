
struct IAsyncActionWithProgress;
template <typename Result>
struct IAsyncOperation;
template <typename Res, typename Prog>
struct IAsyncOperationWithProgress;
}

虽然 IAsyncAction 和 IAsyncActionWithProgress 可以等待异步函数完成，但这些接口不提供任何可观察的结果或返回值。IAsyncOperation 和 IAsyncOperationWithProgress 期望 Result 类型参数来指定异步过程成功完成后可能预期的结果类型。最后，Progress 类型参数由 IAsyncActionWithProgress 和 IAsyncOperationWithProgress 用于提供长时间运行操作在异步函数完成前定期预期的进度信息类型。

等待异步方法结果的方式有几种。我们不会逐一详细介绍，因为这会使这篇文章变得非常冗长。虽然存在其他异步完成方法，但我们只推荐异步 get 方法（它执行阻塞等待）和 co await 异步表达式（它在协程上下文中执行协作式等待）。两者各有优劣，只是功能不同。让我们来看看如何执行阻塞等待。

可以使用 get 方法来创建阻塞等待，如下所示：

```
IAsyncAction async = Samples::CopyAsync();
async.get();
```

保留异步对象的益处微乎其微，因此更推荐以下形式：

```
Samples::CopyAsync().get();
```

至关重要的是要记住，get 方法会阻塞调用线程，直到异步函数完成。因此，不建议在 UI 线程上使用 get 方法，因为这可能导致程序变得迟缓。如果在未优化的构建中尝试这样做，将触发断言。如果出于任何原因不想使用协程，get 方法非常适合控制台应用程序或后台线程。

异步过程完成后，get 函数会将任何结果返回给调用者。IAsyncAction 和 IAsyncActionWithProgress 的返回类型为 void。这对于启动文件复制操作的异步方法可能有好处，但对于读取文件内容的异步方法则不太有用。

让我们在示例中添加另一个异步方法：

```
struct Samples
{
    Samples() = delete;
    static Windows::Foundation::IAsyncAction
    CopyAsync();
    static Windows::Foundation::IAsyncOperation<hstring> ReadAsync();
};
```

使用 ReadAsync 时，get 方法会在进程完成后尽快将 hstring 结果发送给调用者：

```
Samples::CopyAsync().get();
hstring result = Samples::ReadAsync().get();
```

如果 get 方法返回 true，则结果字符串将包含异步函数成功完成后返回的值。如果发生错误，例如，执行可能不会返回。

get 方法的限制在于它不能从 UI 线程调用，并且因为它会锁定调用线程直到异步函数完成，所以无法充分利用机器的并行性。使用协程允许异步函数完成，而无需无限期占用宝贵资源。

## 满足异步完成的需求

现在我们了解了异步接口的一般工作原理，让我们更仔细地了解它们的运作方式。如果对 get 方法提供的阻塞延迟不满意，我们还有哪些额外选择？我们很快就会转换重点，专门讨论协程，但首先，让我们来看看这些异步接口能提供什么。这些接口所指示的契约和状态机既被协程支持使用，也被我们之前看到的 get 方法使用。

我们不会深入细节，因为不需要知道太多，但让我们过一遍基本要点，以便如果需要为某些特殊情况使用它们时做好准备。IAsyncInfo 接口是所有四个异步接口的逻辑祖先。用 IAsyncInfo 能做的事情不多，不幸的是，它之所以存在是因为它增加了一些开销。

值得考虑的 IAsyncInfo 唯一元素是 Status 和 Cancel，它们可用于请求取消不再需要结果的长时间运行操作。

如果需要知道异步方法是否已完成而无需等待它，Status 成员可以提供帮助。

### 示例：

```
auto async = ReadAsync();
if (async.Status() ==
    AsyncStatus::Completed)
{
    auto res = async.GetResults();
    printf("%ls\n", res._r_str());
}
```

GetResults 方法的各个版本由四个异步接口各自提供，而非由 IAsyncInfo 本身提供。它们应仅在异步函数完成后调用。这不应与 C++/WinRT 的 get 方法混淆。Get 由 C++/WinRT 实现，而 GetResults 通过异步方法实现。如果异步方法仍在运行，GetResults 不会阻塞，如果过早调用，最可能会产生 hresult_illegal_method 调用异常。毫无疑问，我们可以开始理解阻塞获取方法的工作原理。从概念上看，它如下所示：

```
auto get() const
{
    if (Status() != AsyncStatus::Completed)
    {
        // Wait for the completion
    }
    return GetResults();
}
```

实际实现稍微复杂一些，但这让我们很好地了解了正在发生的事情。问题是，无论是 IAsyncOperation 还是不返回结果的 IAsyncAction，都会调用 GetResults。原因在于 GetResults 负责传播异步方法实现过程中可能发生的任何错误，并在必要时重新抛出异常。

仍然存在一个问题，即调用者如何等待进程完成。为了演示涉及的内容，我们将创建一个非成员 get 函数。我们将从以下基本轮廓开始，它基于前面的概念轮廓方法：

```
template <typename D>
auto get(D const& async)
{
    if (async.Status() !=
        AsyncStatus::Completed)
    {
        // Wait for the completion
    }
    return async.GetResults();
}
```

由于我们的函数模板适用于所有四个异步接口，我们将单方面使用 return 语句。C++ 语言为泛型性做出了特殊规定，我们可以欣赏这一点。

四个异步接口各自都有一个唯一的 Completed 成员，可用于注册委托，当异步方法完成时将调用该委托。在大多数情况下，C++/WinRT 会自动构造委托。我们现在只需要提供一个类似函数的处理程序，通常是一个 lambda：

```
async.Completed([] (auto& async,
AsyncStatus status)
{
    // Done
});
```

委托的第一个参数将是刚刚完成的异步接口的类型；但是，完成应被视为一个简单的信号。换句话说，不要在 Completed 处理程序中塞入大量代码。我们应该将其视为 noexcept 处理程序，因为如果此处理程序内部出错，异步方法将不知道该怎么办。那么，我们的选择是什么？

我们可以简单地使用事件来通知等待线程。

```
template <typename D>
auto get(D const& async)
{
    if (async.Status() !=
        AsyncStatus::Completed)
    {
        handle signal = CreateEvent(nullptr,
        true, false, nullptr);
        async.Completed([&] (auto&&, auto&&)
        {
            SetEvent(signal.get());
        });
        WaitForSingleObject(signal.get(),
        INFINITE);
    }
    return async.GetResults();
}
```

由于这更高效一些，C++/WinRT 的 get 方法使用带有薄型读写锁的条件变量。

```
template <typename D>
auto get(D const& async)
{
    if (async.Status() == AsyncStatus::Completed)
    {
        slim_mutex b;
        slim_condition_variable cd;
        bool completed = false;
        async.Completed([&](auto&&, auto&&)
        {
            slim_lock_guard const guard(b);
            completed = true;
        });
        cd.notify_one();
    }
    slim_lock_guard guard(b);
    cd.wait(b, [&] { return completed; });
    return async.GetResults();
}
```

如果需要，我们可以使用 C++ 标准库中的互斥锁和条件变量。其思路是，Completed 处理程序用于连接异步完成，可以以多种方式实现。

当然，我们不需要构建 get 函数，协程可能更易于使用且更具适应性。
