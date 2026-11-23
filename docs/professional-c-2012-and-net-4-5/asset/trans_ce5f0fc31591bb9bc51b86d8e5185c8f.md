

必须调用 Task 方法 ConfigureAwait(continueOnCapturedContext: false)。一个说明此有用性的示例是 WPF 应用程序，其中 await 之后的代码不使用任何 UI 元素。在这种情况下，避免切换到同步上下文会更快。

## 使用多个异步方法

在异步方法中，你可以调用不止一个，而是多个异步方法。你如何编码这取决于一个异步方法的结果是否被另一个异步方法所需。

## 顺序调用异步方法

await 关键字可用于调用每个异步方法。在一个方法依赖于另一个方法结果的情况下，这非常有用。这里，对 GreetingAsync 的第二次调用与对 GreetingAsync 的第一次调用的结果完全独立。因此，如果不对每个方法都使用 await，完整方法 MultipleAsyncMethods 可能会更快返回结果，如以下示例所示：

```
private async static void MultipleAsyncMethods()
{
    string s1 = await GreetingAsync("Stephanie");
    string s2 = await GreetingAsync("Matthias");
    Console.WriteLine("Finished both methods.\n" +
        "Result 1: {0}\n Result 2: {1}", s1, s2);
}
```

## 使用组合器

如果异步方法之间不相互依赖，那么不分别对每个方法进行 await，而是将异步方法的返回值赋给 Task 变量，会快得多。GreetingAsync 方法返回 Task<string>。现在这两个方法可以并行运行。组合器可以帮助实现这一点。组合器接受多个相同类型的参数并返回相同类型的值。传递的参数被“组合”为一个。Task 组合器接受多个 Task 对象作为参数并返回一个 Task。

示例代码调用 Task.WhenAll 组合器方法，你可以对其进行 await 以等待两个任务完成：

```
private async static void MultipleAsyncMethodsWithCombinators1()
{
    Task<string> t1 = GreetingAsync("Stephanie");
    Task<string> t2 = GreetingAsync("Matthias");
    await Task.WhenAll(t1, t2);
    Console.WriteLine("Finished both methods.\n" +
        "Result 1: {0}\n Result 2: {1}", t1.Result, t2.Result);
}
```

Task 类定义了 WhenAll 和 WhenAny 组合器。WhenAll 方法返回的 Task 在传递给该方法的所有任务都完成时即完成；WhenAny 方法返回的 Task 在传递给该方法的任意一个任务完成时即完成。

Task 类型的 WhenAll 方法定义了多个重载。如果所有任务都返回相同类型，则可以使用该类型的数组作为 await 的结果。GreetingAsync 方法返回 Task<string>，对该方法进行 await 会得到一个 string。因此，可以使用 Task.WhenAll 来返回一个字符串数组：

```
private async static void MultipleAsyncMethodsWithCombinators2()
{
    Task<string> t1 = GreetingAsync("Stephanie");
    Task<string> t2 = GreetingAsync("Matthias");
    string[] result = await Task.WhenAll(t1, t2);
    Console.WriteLine("Finished both tasks.\n" +
        "Result 1: {0}\nResult 2: {1}", result[0], result[1]);
}
```

## 转换异步模式

.NET Framework 中的并非所有类都在 .NET 4.5 中引入了新的异步方法风格。仍有许多类仅提供使用 BeginXXX 和 EndXXX 方法的异步模式，而不是基于任务的异步方法，使用框架中的不同类时你会看到这一点。

首先，让我们借助委托从之前定义的同步方法 Greeting 创建一个异步方法。Greeting 方法接收一个字符串作为参数并返回一个字符串，因此使用 Func<string, string> 委托变量来引用此方法。根据异步模式，BeginGreeting 方法除了接收 AsyncCallback 和 object 参数外，还接收一个字符串参数并返回 IAsyncResult。EndGreeting 方法返回 Greeting 方法的结果（一个字符串），并接收一个 IAsyncResult 参数。通过此实现，仅使用委托来使实现异步化。

```
private static Func<string, string> greetingInvoker = Greeting;

static IAsyncResult BeginGreeting(string name, AsyncCallback callback,
    object state)
{
    return greetingInvoker.BeginInvoke(name, callback, state);
}

static string EndGreeting(IAsyncResult ar)
{
    return greetingInvoker.EndInvoke(ar);
}
```

现在 BeginGreeting 和 EndGreeting 方法已可用，应将这些方法转换为使用 async 和 await 关键字来获取结果。TaskFactory 类定义了 FromAsync 方法，允许将使用异步模式的方法转换为 TAP。

在示例代码中，Task 类型的第一个泛型参数 Task<string> 定义了被调用方法的返回值。FromAsync 方法的泛型参数定义了方法的输入类型。在此示例中，输入类型再次为 string 类型。使用 FromAsync 方法的参数时，前两个参数是委托类型，用于传递 BeginGreeting 和 EndGreeting 方法的地址。在这两个参数之后，依次是输入参数和 object 状态参数。未使用 object 状态，因此将其赋值为 null。由于 FromAsync 方法返回 Task 类型，在示例代码中为 Task<string>，可以使用 await，如下所示：

```
private static async void ConvertingAsyncPattern()
{
    string s = await Task<string>.Factory.FromAsync<string>(
        BeginGreeting, EndGreeting, "Angela", null);
    Console.WriteLine(s);
}
```

## 错误处理

第 16 章“错误和异常”详细介绍了错误和异常处理。但是，在异步方法的上下文中，你应该了解一些特殊的错误处理方式。

让我们先从一个在延迟后抛出异常的简单方法开始（代码文件 ErrorHandling/Program.cs）：

```
static async Task ThrowAfter(int ms, string message)
{
    await Task.Delay(ms);
    throw new Exception(message);
}
```

如果在不 await 的情况下调用异步方法，可以将异步方法放在 try/catch 块中——但异常不会被捕获。这是因为在 ThrowAfter 抛出异常之前，方法 DontHandle 已经完成。你需要 await ThrowAfter 方法，如以下示例所示：

```
private static void DontHandle()
{
    try
    {
        ThrowAfter(200, "first");
        // exception is not caught because this method is finished
        // before the exception is thrown
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

> 警告 返回 void 的异步方法不能被 await。其问题是，从 async void 方法抛出的异常无法被捕获。因此，最好从异步方法返回 Task 类型。处理程序方法或重写的基类方法不受此规则限制。

## 使用异步方法处理异常

处理异步方法异常的一个好方法是使用 await 并将其包围在 try/catch 语句中，如以下代码片段所示。HandleOneError 方法在异步调用 ThrowAfter 方法后释放线程，但保留对 Task 的引用，以便在任务完成后继续。当这种情况发生时（在此示例中，即两秒后抛出异常时），catch 匹配并调用 catch 块中的代码：

```
private static async void HandleOneError()
{
    try
    {
        await ThrowAfter(2000, "first");
    }
    catch (Exception ex)
    {
        Console.WriteLine("handled {0}", ex.Message);
    }
}
```

## 多个异步方法的异常

如果调用两个各自抛出异常的异步方法会怎样？在以下示例中，首先调用 ThrowAfter 方法，该方法在两秒后抛出消息为 "first" 的异常。此方法完成后，再次调用 ThrowAfter 方法，在一秒后抛出异常。由于第一次调用 ThrowAfter 已经抛出异常，try 块中的代码不会继续调用第二个方法，而是进入 catch 块来处理第一个异常：

```
private static async void StartTwoTasks()
{
    try
    {
        await ThrowAfter(2000, "first");
        await ThrowAfter(1000, "second"); // the second call is not invoked
    } // because the first method throws
    catch (Exception ex)
    {
        Console.WriteLine("handled {0}", ex.Message);
    }
}
```

现在让我们并行启动两次 ThrowAfter 调用。第一个方法在两秒后抛出异常，第二个方法在一秒后抛出异常。使用 Task.WhenAll 你可以等待两个任务都完成，无论是否抛出异常。因此，等待约两秒后，Task.WhenAll 完成，异常会被 catch 语句捕获。但是，你只会看到传递给 WhenAll 方法的第一个任务的异常信息。它不是最先抛出异常的任务（即第二个任务），而是列表中的第一个任务：

```
private static async void StartTwoTasksParallel()
{
    try
    {
        Task t1 = ThrowAfter(2000, "first"),
        Task t2 = ThrowAfter(1000, "second");
        await Task.WhenAll(t1, t2);
    }
    catch (Exception ex)
    {
        // just display the exception information of the first task
        // that is awaited within WhenAll
        Console.WriteLine("handled {0}", ex.Message);
    }
}
```

获取所有任务异常信息的一种方法是在 try 块之外声明任务变量 t1 和 t2，以便从 catch 块中访问它们。在这里，你可以检查任务的状态，使用 IsFaulted 属性确定它们是否处于故障状态。在发生异常时，IsFaulted 属性返回 true。异常信息本身可以通过 Task 类的 Exception.InnerException 访问。下一部分演示了另一种通常更好的方法，用于从所有任务中检索异常信息。

## 使用 AggregateException 信息

要获取所有失败任务的异常信息，可以将 Task.WhenAll 的结果写入一个 Task 变量。然后对该任务进行 await，直到所有任务完成。否则异常仍然会

