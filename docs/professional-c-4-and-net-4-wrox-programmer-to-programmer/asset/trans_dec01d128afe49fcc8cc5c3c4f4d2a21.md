

委托 是调用者的所有输入参数，加上用于获取状态和映射操作结果的 AsyncOperation 参数。

```
public void LongTaskAsync(string input, object taskId)
{
    AsyncOperation asyncOp = AsyncOperationManager.CreateOperation(taskId);

    lock (userStateDictionary)
    {
        if (userStateDictionary.ContainsKey(taskId))
            throw new ArgumentException("*taskId must be unique", "*taskId");

        userStateDictionary[taskId] = asyncOp;
    }

    Action<string, AsyncOperation> LongTaskDelegate = DoLongTask;

    LongTaskDelegate.BeginInvoke(input, asyncOp, null, null);
}
```

现在使用委托异步调用方法 DoLongTask()。可以调用同步方法 LongTask() 来获取输出值。

因为同步方法中可能发生的异常不应该直接导致后台线程崩溃，所以会捕获任何异常，并用类型为 Exception 的变量 e 将其记住。最后，调用 CompletionMethod() 来通知调用者结果。

```
// running in a background thread
private void DoLongTask(string input, AsyncOperation asyncOp)
{
    Exception e = null;
    string output = null;
    try
    {
        output = LongTask(input);
    }
    catch (Exception ex)
    {
        e = ex;
    }

    this.CompletionMethod(output, e, false, asyncOp);
}
```

通过 CompletionMethod 的实现，在移除操作时会清理 userStateDictionary。AsyncOperation 对象的 PostOperationCompleted() 方法结束异步操作的生命周期。PostOperationCompleted() 方法确保根据应用程序类型在所需线程上调用委托。为了获取有关调用者的信息，会创建 LongTaskCompletedEventArgs 类型的对象并将其传递给方法 PostOperationCompleted()。

```
private void CompletionMethod(string output, Exception ex,
    bool cancelled, AsyncOperation asyncOp)
{
    lock (userStateDictionary)
    {
        userStateDictionary.Remove(asyncOp.UserSuppliedState);
    }

    // results of the operation
    asyncOp.PostOperationCompleted(onCompletedDelegate,
    new LongTaskCompletedEventArgs(output, ex, cancelled,
    asyncOp.UserSuppliedState));
}
```

为了向调用者传递信息，类 LongTaskCompletedEventArgs 派生自基类 AsyncCompletedEventArgs，并添加了一个包含输出信息的属性。在构造函数中，调用基构造函数以传递异常、取消和用户状态信息。

```
public class LongTaskCompletedEventArgs : AsyncCompletedEventArgs
{
    public LongTaskCompletedEventArgs(string output, Exception e,
        bool cancelled, object state) : base(e, cancelled, state)
    {
        this.output = output;
    }

    private string output;

    public string Output
    {
        get
        {
            RaiseExceptionIfNecessary();
            return output;
        }
    }
}
```

方法 asyncOp.PostOperationCompleted() 使用 onCompletedDelegate。此委托已初始化为引用方法 LongTaskCompletion。LongTaskCompletion 需要满足 SendOrPostCallBackDelegate 的参数要求。实现只是将参数强制转换为 LongTaskCompletedEventArgs，即传递给 PostOperationCompleted 方法的对象类型，并调用方法 OnLongTaskCompleted。

```
private void LongTaskCompleted(object operationState)
{
    var e = operationState as LongTaskCompletedEventArgs;
    OnLongTaskCompleted(e);
}
```

OnLongTaskCompleted 随后仅触发事件 LongTaskCompleted，以将 LongTaskCompletedEventArgs 返回给调用者。

```
protected void OnLongTaskCompleted(LongTaskCompletedEventArgs e)
{
    if (LongTaskCompleted != null)
        LongTaskCompleted(this, e);
}
```

创建组件后，使用它非常简单。事件 LongTaskCompleted 被分配给方法 Comp_LongTaskCompleted，并调用方法 LongTaskAsync()。使用简单的控制台应用程序，你会发现事件处理程序 Comp_LongTaskCompleted 是从与主线程不同的线程调用的。（这与 Windows Forms 应用程序不同，如下面的代码所示。）

```
static void Main()
{
    Console.WriteLine("Main thread: {0}",
        Thread.CurrentThread.ManagedThreadId);
    AsyncComponent comp = new AsyncComponent();
    comp.LongTaskCompleted += Comp_LongTaskCompleted;
    comp.LongTaskAsync("input", 33);
    Console.ReadLine();
}
static void Comp_LongTaskCompleted(object sender,
    LongTaskCompletedEventArgs e)
{
    Console.WriteLine("completed: result: {0}, thread: {1}", e.Output,
        Thread.CurrentThread.ManagedThreadId);
}
```

代码片段 AsyncComponent/Program.cs

使用 Windows Forms 应用程序时，SynchronizationContext 设置为 WindowsFormsSynchronizationContext — 这就是为什么事件处理程序代码在同一线程中调用的原因：

```
WindowsFormsSynchronizationContext syncContext =
    new WindowsFormsSynchronizationContext();
SynchronizationContext.SetSynchronizationContext(syncContext);
```

## 摘要

本章探讨了如何使用 System.Threading 命名空间编写使用多个线程的应用程序，以及使用 System.Threading.Tasks 命名空间编写多个任务的应用程序。在应用程序中使用多线程需要仔细规划。线程过多可能会导致资源问题，而线程不足可能会导致应用程序显得迟缓且性能不佳。使用任务，你可以获得对线程的抽象。这种抽象有助于你不创建过多线程，因为线程是从池中重用的。

你已经了解了创建多个线程的各种方法，例如使用委托、计时器、ThreadPool 和 Thread 类。已经探讨了各种同步技术，例如简单的 lock 语句，以及 Monitor、Semaphore 和 Event 类。你已经了解了如何使用 IAsyncResult 接口和基于事件的异步模式进行异步编程。

.NET Framework 中的 System.Threading 命名空间为你提供了多种操作线程的方法；然而，这并不意味着 .NET Framework 会为你处理所有多线程的困难任务。你需要考虑线程优先级和同步问题。本章讨论了这些问题以及如何在 C# 应用程序中为其编码。它还探讨了与死锁和竞态条件相关的问题。

请记住，如果你打算在 C# 应用程序中使用多线程，仔细规划需要成为你努力的主要部分。

以下是关于线程的一些最终准则：

- 尽量将同步要求降到最低。同步很复杂且会阻塞线程。如果你尽量避免共享状态，就可以避免同步。当然，这并不总是可行的。
- 类的静态成员应该是线程安全的。通常，.NET Framework 中的类也是这种情况。
- 实例状态不需要是线程安全的。为了获得最佳性能，同步最好在需要它的类之外使用，而不是用于类的每个成员。.NET Framework 类的实例成员通常不是线程安全的。在 MSDN 库中，你可以在 Thread Safety 部分找到 Framework 中每个类的此信息。

下一章介绍了另一个核心 .NET 主题：安全。

## 21

## 安全

## 本章内容？

- 身份验证和授权
- 密码学
- 资源访问控制
- 代码访问安全

安全有几个关键元素，你需要在使应用程序安全时加以考虑。其中之一是应用程序的用户。访问应用程序的究竟是真正的用户，还是冒充用户的人？如何信任这个用户？如你在本章中将看到的，用户首先需要经过身份验证，然后进行授权以验证用户是否被允许使用请求的资源。

存储或通过网络发送的数据又如何？是否可能有人访问这些数据，例如，通过使用网络嗅探器？在这里，数据加密很重要。某些技术，例如 Windows Communication Foundation (WCF)，通过简单配置提供加密功能，因此你可以看到幕后发生了什么。

另一个方面是应用程序本身。如果应用程序由 Web 提供商托管，又该如何？如何限制应用程序不对服务器造成危害？

本章探讨了 .NET 中可用于帮助你管理安全性的功能，并向你展示了 .NET 如何保护你免受恶意代码的侵害、如何管理安全策略，以及如何以编程方式访问安全子系统。

## 身份验证和授权

安全的两个基本支柱是身份验证和授权。身份验证是识别用户的过程，授权随后发生以验证已识别的用户是否被允许访问特定资源。

## 标识和主体

你可以使用标识来识别运行应用程序的用户。WindowsIdentity 类表示 Windows 用户。如果你不使用 Windows 帐户来标识用户，可以使用其他

