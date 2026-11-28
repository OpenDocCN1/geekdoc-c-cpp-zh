

task.Start();
return task;

此版本创建一个 Task<int> 对象，并提供一个委托（Level 36）供任务运行。上面的代码使用 lambda 语句（Level 38）来定义任务的工作。任务不会开始执行此代码，直到你调用其 Start() 方法。

很容易忘记调用 Start()，因此下面的替代方案通常更好：

```csharp
Task<int> AddOnEuropa(int a, int b)
{
    return Task.Run(() =>
    {
        Thread.Sleep(3000);
        return a + b;
    });
}
```

静态 Task.Run 方法一次性处理创建任务和启动任务。这使我们的代码更简单。Task.Run 是大多数情况下启动新任务的首选方式。

我们稍后会再次讨论此方法并使其更出色，但现在让我们将注意力转移到调用方。你如何与方法返回的 Task 或 Task<T> 对象进行交互？

你可以对方法返回的 Task（或 Task<T>）对象做的第一件事是调用其 Wait 方法。这会挂起当前线程并等待任务完成：

```csharp
Task<int> additionTask = AddOnEuropa(2, 3);
additionTask.Wait();
```

对于泛型 Task<T> 任务，你可能需要计算结果，可通过 Result 属性访问：

```csharp
Task<int> additionTask = AddOnEuropa(2, 3);
additionTask.Wait();
int result = additionTask.Result;
Console.WriteLine(result);
```

如果任务仍在运行，Result 会自动等待任务完成，因此同时调用 Wait() 和 Result 是多余的。

调用 Wait 或 Result 在哲学上与调用 Thread.Join 相同。虽然我们正在使用任务，但尚未获得任何实质性的异步优势。

我们可以做的一项改进是创建第二个任务作为第一个任务的延续。延续本质上与回调相同，只是使用任务实现。这段代码将 Console.WriteLine 语句放入延续中：

```csharp
Task<int> additionTask = AddOnEuropa(2, 3);
Task addAndDisplay = additionTask.ContinueWith(t => Console.WriteLine(t.Result));
```

ContinueWith 接受类型为 Action<Task> 的委托参数，允许延续检查前一个任务的结果。ContinueWith 返回第二个任务，该任务要在前一个任务完成后才会开始。还有一个 ContinueWith 的泛型重载，用于你希望该延续任务本身返回值的情况：

```csharp
Task<double> moreMath = additionTask.ContinueWith<double>(t => t.Result * 2);
```

ContinueWith 有许多其他重载。我们很快将采用不同的任务处理方式，因此这里跳过详细信息，但有朝一日值得去了解。

## async 和 await 关键字

虽然之前的代码是处理任务的不错方式，但 C# 语言有一些内置机制使得使用任务更加直接：async 和 await 关键字。await 关键字是一种方便的方式，用于指示方法应异步等待任务完成，并将方法的其余部分作为延续来调度。

```csharp
int result = await AddOnEuropa(2, 3);
Console.WriteLine(result);
```

```csharp
Task<int> AddOnEuropa(int a, int b)
{
    return Task.Run(() =>
    {
        Thread.Sleep(3000);
        return a + b;
    });
}
```

这段代码隐藏了一个关键点：你只能在标记为 async 的方法中使用 await。这段代码位于我们的主方法中，编译器会自动在生成的方法上添加 async。但在其他每个方法中，你都需要自己添加：

```csharp
async Task DoWork()
{
    int result = await AddOnEuropa(2, 3);
    Console.WriteLine(result);
}
```

这种异步代码版本比我们见过的其他版本更加简洁。我们的主方法除了 await 之外保持不变。AddOnEuropa 也与原始同步版本非常相似，区别在于使用了 Task.Run 并返回 Task<int> 而不是普通的 int。编译器会为你处理其他一切。编译器甚至足够智能，可以将任务中抛出的任何异常传播，使等待的方法能够处理它们（Level 35），尽管它们可能发生在单独的线程上。

关于 DoWork 方法的一个有趣之处是，尽管它声明返回 Task，但没有 return 语句。同样，如果我们有一个声明返回 Task<int> 的方法，我们可能会看到它返回 int，而不是 Task<int>。这是编译器用来使其正确工作的魔法的一部分。编译器生成返回任务的代码；它只是不可见，隐藏在 await 之后。

并非每个方法都可以是 async 方法。只支持某些返回类型。以下三种是最常见的：void、Task 或 Task<T>。

当你期望异步任务产生结果时，请使用 Task<T>。当没有特定结果，但你仍需知道任务何时完成以便之后执行工作时，可以使用 Task。仅对“发射即忘记”任务使用 void，即没有人需要知道它何时完成。如果方法的返回类型是 void，则其他代码将无法对其进行 await。

async 方法可以包含多个 await。请考虑以下两个示例：

```csharp
int result1 = await AddOnEuropa(2, 3);
int result2 = await AddOnEuropa(4, 5);
int result3 = await AddOnEuropa(result1, result2);
Console.WriteLine(result3);
```

以及：

```csharp
Task<int> firstAdd = AddOnEuropa(2, 3);
Task<int> secondAdd = AddOnEuropa(4, 5);

int result = await AddOnEuropa(await firstAdd, await secondAdd);
Console.WriteLine(result);
```

两者通常做同样的事情（在欧罗巴上执行三次加法）并使用多个 await。await 的位置很重要。在第一个示例中，第二次 AddOnEuropa 调用要在第一个完成后才会发生。在第二个示例中，第二次 AddOnEuropa 调用发生在我们等待第一个任务之前。这两个长时间运行的加法是同时进行的。

async 和 await 关键字会触发大量编译器魔法，使你的生活更轻松。这是进行异步编程时应采用的方法。你仍然会发现有时需要使用 ContinueWith、Wait 和 Result 等内容，但大多数时候，async 和 await 是你的最佳选择。

## 谁在运行我的代码？

任务表示小型异步作业；它们不是线程，不能直接运行代码。必须由线程运行每一行代码。

让我们先谈谈 Task.Run 方法，这是进入异步代码的典型入口。当你调用此方法时，它会将任务交给线程池。如前一级所学，创建和维护线程的成本很高。线程池是一组待命的线程集合，等待运行类似任务表示的小作业。线程池本身（由静态 System.Threading.ThreadPool 类表示）管理何时创建更多线程或清理利用率不足的线程。它做得非常出色，因此你很少需要担心调整其行为。当任务交给线程池时，下一个可用线程将运行任务的代码。（注意，有方法可以让 Task.Run 在任务特别长时间运行时在专用线程上运行。很少有任务是这样。）

虽然线程池中的线程通常参与异步代码，但让我们更详细地看一下。考虑这段代码：

```csharp
async Task AsynchronousMethod()
{
    Console.WriteLine("A");
    Task task = Task.Run(() => { Console.WriteLine("B"); });
    Console.WriteLine("C");
    await task;
    Console.WriteLine("D");
}
```

哪个线程将运行每个 Console.WriteLine？

以下内容很重要，因为常被误解：仅仅因为一个方法返回 Task 或具有 async 关键字，并不意味着整个方法都会异步运行！调用 AsynchronousMethod 的原始线程会尽可能多地完成工作。

该初始线程将运行 Console.WriteLine("A")；它也将是调用 Task.Run 的线程，该调用将 "B" 调度到线程池中稍后运行。如果在调用 await task; 时任务已完成，则调用线程将继续执行到方法末尾，并运行 "D" 行。

这段代码创建一个可能需要一些时间才能运行的任务，因此很可能在执行 await task; 之前任务尚未完成。相比之下，使用 FromResult 创建的任务在创建时即已完成。这加强了这样一个观点：仅仅涉及任务并不意味着任何事情都在异步发生。

Task.Run 将 Console.WriteLine("B") 行调度到线程池上。线程池中的一个线程将运行它。

await task; 行不需要专门有一个线程来等待它。这是编译器生成的 async 和 await 机制的一部分，它将此点用作初始任务之后延续的分割点。

因此，如果必须等待任务，那么谁来运行 await 之后的延续？这个问题最难回答，因为这取决于具体情况。在某些上下文或场景中，我们希望特定线程（或一组线程）来运行延续。例如，大多数 UI 框架都是单线程的——只有“UI 线程”这一个线程可以与屏幕上的控件交互。在这些情况下，延续需要找到返回 UI 线程的路径。

任务包含同步上下文的概念。同步上下文的工作是表示任务发源的这些情况或上下文之一，以便延续能找到回家的路。当存在同步上下文时，默认行为是确保延续在那里运行。对于 UI 应用程序，这会将延续放回 UI 线程。如果没有同步上下文（如控制台应用程序的情况），则延续通常会保持原位，线程池线程会处理 Console.WriteLine("D")。

大多数时候，延续在什么上下文中运行并不重要。与其让系统想办法将其返回到原始上下文，不如有时告诉任务使用 ConfigureAwait(false) 在线程池上继续运行任何延续会很有帮助：

```csharp
await task.ConfigureAwait(false);
```

false 表示不应返回到初始上下文，而 true 是默认值。

关于谁在运行异步代码的最后一点：有些代码不需要任何线程来运行。例如，如果你发出 Internet 请求（或发送到欧罗巴，就像我们之前的示例所假装的那样），我们不需要一个线程坐在那里等待并消耗 CPU 周期。请求可以完全在我们的计算机之外发生！在这些情况下，异步操作并非在任何线程上发生，这使所有线程都可以用于其他工作。

下面是一个示例。我们之前在这一级中使用了 Thread.Sleep(3000) 来延迟一段时间。还有另一种选择：Task.Delay(3000)。这将返回一个 Task，该任务在指定的时间段（以毫秒为单位）过去之前不会完成。也就是说，虽然 Thread.Sleep 会让线程暂时停止工作，但 Task.Delay(3000) 不会：

```csharp
Task<int> AddOnEuropa(int a, int b)
{
    return Task.Run(async () =>
    {
        await Task.Delay(3000);
```

