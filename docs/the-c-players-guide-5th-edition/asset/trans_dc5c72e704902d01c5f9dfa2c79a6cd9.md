

task.Start();
return task;

此版本创建一个 Task<int> 对象，并为任务提供一个委托（Level 36）来运行。上述代码使用 lambda 语句（Level 38）来定义任务的工作。在调用其 Start() 方法之前，任务不会开始执行此代码。

很容易忘记调用 Start()，因此下面的替代方案通常更好：

```
Task<int> AddOnEuropa(int a, int b)
{
    return Task.Run(() =>
    {
        Thread.Sleep(3000);
        return a + b;
    });
}
```

静态 Task.Run 方法一次性处理创建任务并启动它。这使我们的代码更简单。Task.Run 是大多数情况下启动新任务的首选方式。

我们稍后会重新讨论此方法并使其更好，但让我们将注意力转移到调用方。如何与方法返回的 Task 或 Task<T> 对象进行交互？

对方法返回的 Task（或 Task<T>）对象，你首先可以做的就是调用其 Wait 方法。这会挂起当前线程，并等待任务完成：

```
Task<int> additionTask = AddOnEuropa(2, 3);
additionTask.Wait();
```

对于泛型 Task<T> 任务，你可能需要计算结果，可通过 Result 属性访问：

```
Task<int> additionTask = AddOnEuropa(2, 3);
additionTask.Wait();
int result = additionTask.Result;
Console.WriteLine(result);
```

如果任务仍在运行，Result 会自动等待任务完成，因此同时调用 Wait() 和 Result 是多余的。

调用 Wait 或 Result 在哲学上与调用 Thread.Join 相同。虽然我们在使用任务，但尚未获得任何实质性的异步优势。

我们可以做的一项改进是创建第二个任务作为第一个任务的延续。延续本质上与回调相同，只是使用任务来实现。这段代码将 Console.WriteLine 语句放入延续中：

```
Task<int> additionTask = AddOnEuropa(2, 3);
Task addAndDisplay = additionTask.ContinueWith(t => Console.WriteLine(t.Result));
```

ContinueWith 接受类型为 Action<Task> 的委托参数，允许延续检查前一个任务的结果。ContinueWith 返回第二个任务，该任务在前一个任务完成之前不会开始。还有一个 ContinueWith 的泛型重载，用于希望延续任务本身返回值的情况：

```
Task<double> moreMath = additionTask.ContinueWith<double>(t => t.Result * 2);
```

ContinueWith 有许多其他重载。我们很快将为任务采用不同的方法，因此这里跳过详细信息，但有朝一日值得去了解。

## async 和 await 关键字

虽然之前的代码是处理任务的不错方式，但 C# 语言有一些内置机制使得处理任务更加简单直接：async 和 await 关键字。await 关键字是一种方便的方式，用于指示方法应异步等待任务完成，并将方法的其余部分作为延续来调度。

```csharp
int result = await AddToEuropa(2, 3);
Console.WriteLine(result);
```

```csharp
Task<int> AddToEuropa(int a, int b)
{
    return Task.Run(() =>
    {
        Thread.Sleep(3000);
        return a + b;
    });
}
```

这段代码隐藏了一个关键点：只能在标记为 async 的方法中使用 await。这段代码位于我们的主方法中，编译器会自动在生成的方法上添加 async。但在其他每个方法中，你都需要自己添加：

```csharp
async Task DoWork()
{
    int result = await AddToEuropa(2, 3);
    Console.WriteLine(result);
}
```

这种异步代码版本比我们见过的其他版本更简洁。我们的主方法除了 await 之外保持不变。AddToEuropa 也与原始同步版本非常相似，区别在于使用了 Task.Run 并返回 Task<int> 而不是普通的 int。编译器会为你处理其他一切。编译器甚至足够智能，可以将任务中抛出的任何异常传播，使等待的方法能够处理它们（Level 35），尽管它们可能发生在单独的线程上。

关于 DoWork 方法一个有趣的地方是，尽管它声明返回 Task，但没有 return 语句。同样，如果有一个方法声明返回 Task<int>，我们可能会看到它返回 int，而不是 Task<int>。这是编译器魔法的一部分，用于使其正确工作。编译器生成返回任务的代码；它只是不可见，隐藏在 await 之后。

并非每个方法都可以是 async 方法。只支持某些返回类型。以下三种是最常见的：void、Task 或 Task<T>。

当期望异步任务产生结果时，使用 Task<T>。当没有特定结果，但仍需知道任务何时完成以便之后执行工作时，可以使用 Task。仅对“发射即忘记”任务使用 void，即没有人需要知道其何时完成。如果方法的返回类型是 void，则其他代码无法对其进行 await。

async 方法可以包含多个 await。考虑以下两个示例：

```
int result1 = await AddOnEuropa(2, 3);
int result2 = await AddOnEuropa(4, 5);
int result3 = await AddOnEuropa(result1, result2);
Console.WriteLine(result3);
```

以及：

```
Task<int> firstAdd = AddOnEuropa(2, 3);
Task<int> secondAdd = AddOnEuropa(4, 5);

int result = await AddOnEuropa(await firstAdd, await secondAdd);
Console.WriteLine(result);
```

两者通常做同样的事情（在欧罗巴上执行三次加法）并使用多个 **await**。**await** 的位置很重要。在第一个示例中，第二次对 **AddOnEuropa** 的调用要等到第一次完成后才会发生。在第二个示例中，第二次对 **AddOnEuropa** 的调用发生在我们等待第一个任务之前。这两个长时间运行的加法是同时进行的。

**async** 和 **await** 关键字会触发大量编译器魔法，使你的生活更轻松。这是进行异步编程时应采用的方法。你仍然会发现有时需要使用 **ContinueWith**、**Wait** 和 **Result**，但大多数情况下，**async** 和 **await** 是你的最佳选择。

## 谁在运行我的代码？

任务表示小型异步作业；它们不是线程，也不能直接运行代码。必须由线程运行每一行代码。

首先来谈谈 **Task.Run** 方法，它是进入异步代码的典型入口。调用此方法时，它会将任务交给 **线程池**。如前一级所学，创建和维护线程的代价很高。线程池是一组待命的线程集合，等待运行类似任务的小型作业。线程池本身（由静态 **System.Threading.ThreadPool** 类表示）管理何时创建更多线程或清理利用率不足的线程。它做得非常出色，因此你很少需要担心调整其行为。当任务交给线程池时，下一个可用线程将运行任务的代码。（注意，如果任务特别长时间运行，有方法可以让 **Task.Run** 在专用线程上运行，但这种情况很少见。）

虽然线程池中的线程通常参与异步代码，但让我们更详细地看一下。考虑这段代码：

```
async Task AsynchronousMethod()
{
    Console.WriteLine("A");
    Task task = Task.Run(() => { Console.WriteLine("B"); });
    Console.WriteLine("C");
    await task;
    Console.WriteLine("D");
}
```

哪个线程将运行每个 **Console.WriteLine**s？

以下内容很重要，因为常被误解：仅因为方法返回 **Task** 或带有 **async** 关键字，并不意味着整个方法都会异步运行！调用 **AsynchronousMethod** 的原始线程会尽可能完成尽可能多的工作。

该初始线程将运行 `Console.WriteLine("A");`；它也将是调用 `Task.Run` 的线程，该调用将 "B" 调度到线程池中稍后执行。如果在调用 `await task;` 时 `task` 已完成，则调用线程将继续运行到方法末尾，并运行 "D" 行。

这段代码创建一个可能需要一些时间才能运行的任务，因此很可能在执行 `await task;` 之前任务尚未完成。相比之下，使用 `FromResult` 创建的任务在创建时即已完成。这强化了这样一个观点：仅因为涉及任务，并不意味着任何事情都在异步发生。

`Task.Run` 将 `Console.WriteLine("B");` 行调度到线程池。线程池中的一个线程将运行它。

`await task;` 行不需要专门的线程来等待它。这是编译器生成的 `async` 和 `await` 机制的一部分，它将此点用作初始任务之后延续的分割点。

因此，如果必须等待任务，那么 `await` 之后谁来运行延续？这个问题最难回答，因为这取决于具体情况。在某些上下文或场景中，我们希望特定线程（或一组线程）来运行延续。例如，大多数 UI 框架都是单线程的——只有一个线程（“UI 线程”）可以与屏幕上的控件交互。在这些情况下，延续需要找到返回 UI 线程的路径。

任务包含*同步上下文*的概念。同步上下文的工作是表示任务源自的这些情况或上下文之一，以便延续能找到回家的路径。当存在同步上下文时，默认行为是确保延续在该处运行。对于 UI 应用程序，这会将延续放回 UI 线程。如果没有同步上下文（如控制台应用程序的情况），则延续通常会留在原处，线程池线程将处理 `Console.WriteLine("D");`。

大多数时候，延续在什么上下文中运行并不重要。与其让系统想办法将其返回到原始上下文，不如有时告诉任务使用 `ConfigureAwait(false)` 在线程池上继续运行任何延续：

```
await task.ConfigureAwait(false);
```

`false` 表示不应返回到初始上下文，尽管 `true` 是默认值。

关于谁在运行异步代码的最后一点：有些代码根本不需要*任何*线程来运行。例如，如果你发出 Internet 请求（或者像我们之前示例中假装的那样发送到欧罗巴），我们不需要一个线程坐在那里等待并消耗 CPU 周期。请求可以完全在我们的计算机之外发生！在这些情况下，异步操作并不在*任何*线程上发生，这使得所有线程都可以去做其他工作。

下面是一个示例。我们在本级中之前使用了 `Thread.Sleep(3000);` 来延迟一段时间。还有另一个选项：`Task.Delay(3000)`。这将返回一个 `Task`，直到指定的时间段（以毫秒为单位）过去后才会完成。也就是说，`Thread.Sleep` 会让线程暂时停止工作，而 `Task.Delay(3000)` 则不会：

```
Task<int> AddOnEuropa(int a, int b)
{
    return Task.Run(async () =>
    {
        await Task.Delay(3000);

