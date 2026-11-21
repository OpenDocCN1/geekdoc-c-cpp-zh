

## 异步性和可扩展性

异步性是一个强大的概念，如果你正在构建大型解决方案（例如企业 Web 应用程序和服务），则需要理解它。Web 服务器通常拥有有限的资源来处理来自潜在庞大受众的请求，受众中的每个成员都期望其请求能够快速处理。在许多情况下，用户请求可以调用一系列操作，这些操作单独执行可能需要相当长的时间（也许长达一两秒）。例如，考虑一个电子商务系统，其中用户正在查询产品目录或下订单。这两项操作通常涉及读取和写入存储在数据库中的数据，该数据库可能由远程于 Web 服务器的数据库服务器管理。许多 Web 服务器只能支持有限数量的并发连接，如果与连接关联的线程正在等待 I/O 操作完成，则该连接实际上被阻塞。如果线程创建一个单独的任务来异步处理 I/O，则可以释放该线程并将连接回收给另一位用户。这种方法比同步实现此类操作具有更好的可扩展性。

有关示例以及为什么在这种情况下执行同步 I/O 不好的详细说明，请阅读公共 Microsoft Patterns & Practices Git 存储库中关于同步 I/O 反模式的内容，网址为 https://github.com/mspnp/performance-optimization/tree/master/SynchronousIO。

## 实现异步方法

异步方法是指不阻塞其启动运行所在的当前线程的方法。当应用程序调用异步方法时，隐含的契约期望该方法能够很快将控制权返回给调用环境，并在单独的线程上执行其工作。退出的定义不是一个数学定义的量，但期望是，如果异步方法执行可能对调用者造成明显延迟的操作，则应使用后台线程来执行，从而使调用者能够继续在当前线程上运行。这个过程听起来很复杂，在早期版本的 .NET 中确实如此。但是，C# 现在提供了 async 方法修饰符和 await 运算符，将大部分这种复杂性抽象给编译器——这意味着（大多数时候）你不再需要关心多线程的复杂细节。

## 定义异步方法：问题

你已经了解如何使用 Task 对象实现并发操作。快速回顾一下，当你使用 Task 类型的 Start 或 Run 方法启动任务时，公共语言运行库 (CLR) 会使用其自身的调度算法将任务分配给线程，并在操作系统方便且有足够资源时运行该线程。这种方法使你的代码摆脱了识别和管理计算机工作负载的要求。如果你需要在特定任务完成时执行另一项操作，则有以下选择：

- 你可以使用 Task 类型公开的某个 Wait 方法手动等待任务完成，然后启动新操作，可能通过定义另一个任务来实现。
- 你可以定义一个继续项。继续项只是指定在给定任务完成时要执行的操作。.NET 运行库会在原始任务完成时自动将继续项作为任务调度执行。继续项会复用原始任务的同一线程。

但是，尽管 Task 类型为操作提供了方便的概括，你仍然经常需要编写极其笨拙的代码来解决开发人员在使用后台线程时遇到的一些常见问题。例如，假设你定义了以下方法，该方法执行一系列必须串行运行的长时间运行操作，然后在屏幕上的 TextBox 控件中显示一条消息：

```
private void slowMethod()
{
    doFirstLongRunningOperation();
    doSecondLongRunningOperation();
    doThirdLongRunningOperation();
    message.Text = "Processing Completed";
}
```

```
private void doFirstLongRunningOperation()
{
    ...
}
```

```
private void doSecondLongRunningOperation()
{
    ...
}
```

```
private void doThirdLongRunningOperation()
{
    ...
}
```

如果从用户界面代码（例如按钮控件的 Click 事件处理程序）调用 slowMethod，则用户界面将在该方法完成之前无响应。你可以通过使用 Task 对象运行 doFirstLongRunningOperation 方法，并为同一 Task 定义继续项来依次运行 doSecondLongRunningOperation 和 doThirdLongRunningOperation 方法，从而使 slowMethod 方法更具响应性，如下所示：

```
private void slowMethod()
{
    Task task = new Task(doFirstLongRunningOperation);
    task.ContinueWith(doSecondLongRunningOperation);
    task.ContinueWith(doThirdLongRunningOperation);
    task.Start();
    message.Text = "Processing Completed"; // When does this message appear?
}
```

```
private void doFirstLongRunningOperation()
{
    ...
}
private void doSecondLongRunningOperation(Task t)
{
    ...
}
private void doThirdLongRunningOperation(Task t)
{
    ...
}
```

虽然此重构看起来相当简单，但你应注意几点。具体来说，doSecondLongRunningOperation 和 doThirdLongRunningOperation 方法的签名已更改，以满足继续项的要求。（引发继续项的 Task 对象作为参数传递给继续项方法。）更重要的是，你需要问自己：“消息何时在 TextBox 控件中显示？”第二点的问题是，尽管 Start 方法启动了 Task 操作，但它不会等待其完成，因此消息会在处理进行时出现，而不是在处理完成后出现。

这是一个有些简单的示例，但一般原则很重要，并且至少有两种解决方案。第一种是在显示消息之前等待 Task 操作完成，如下所示：

```
private void slowMethod()
{
    Task task = new Task(doFirstLongRunningOperation);
    task.ContinueWith(doSecondLongRunningOperation);
    task.ContinueWith(doThirdLongRunningOperation);
    task.Start();
    task.Wait();
    message.Text = "Processing Completed";
}
```

但是，对 Wait 方法的调用现在会阻塞执行 slowMethod 方法的线程，从而抵消了最初使用 Task 操作的目的。

> **重要** 一般而言，你绝不应直接在用户界面线程中调用 Wait 方法。

更好的解决方案是定义一个显示消息的继续项，并安排其仅在 doThirdLongRunningOperation 方法完成时运行，这样你就可以删除对 Wait 方法的调用。你可能会想按照以下代码中以粗体显示的方式将此继续项实现为委托（请记住，继续项会将 Task 对象作为参数传递；这就是委托中 t 参数的目的）：

```
private void slowMethod()
{
    Task task = new Task(doFirstLongRunningOperation);
    task.ContinueWith(doSecondLongRunningOperation);
    task.ContinueWith(doThirdLongRunningOperation);
    task.ContinueWith(t => message.Text = "Processing Complete");
    task.Start();
}
```

不幸的是，这种方法又暴露了一个问题。如果你尝试在调试模式下运行此代码，会发现最终的继续项会生成一个 System.Exception 异常，其相当晦涩的消息为：The application called an interface that was marshalled for a different thread。这里的问题是，只有用户界面线程可以操作用户界面控件，而现在你正尝试从另一个线程（即用于运行 Task 操作的线程）向 TextBox 控件写入内容。

你可以通过使用 Dispatcher 对象来解决此问题。Dispatcher 对象是用户界面基础结构的一个组件，你可以通过调用其 RunAsync 方法向其发送请求，以便在用户界面线程上执行工作。此方法接受一个 Action 委托，用于指定要运行的代码。Dispatcher 对象和 RunAsync 方法的详细信息超出了本书的范围，但以下示例展示了如何从继续项中使用它们来显示 slowMethod 方法所需的消息：

```
private void slowMethod()
{
    Task task = new Task(doFirstLongRunningOperation);
    task.ContinueWith(doSecondLongRunningOperation);
    task.ContinueWith(doThirdLongRunningOperation);
    task.ContinueWith(t => this.Dispatcher.RunAsync(
        CoreDispatcherPriority.Normal,
        () => message.Text = "Processing Complete"));
    task.Start();
}
```

这可行，但混乱且难以维护。你现在有一个委托（继续项）来指定另一个委托（由 RunAsync 运行的代码）。

![](img/9e8943a8ec32fe260d556824a524bdf0_628_0.png)

## 定义异步方法：解决方案

C# 中 async 和 await 关键字的目的是使你能够定义和调用可以异步运行的方法。这意味着你不必关心指定继续项或安排代码在 Dispatcher 对象上运行，以确保数据在正确的线程上被操作。简单来说：

- async 修饰符指示方法包含可以异步运行的功能。
- await 运算符指定应执行此异步功能的点。

