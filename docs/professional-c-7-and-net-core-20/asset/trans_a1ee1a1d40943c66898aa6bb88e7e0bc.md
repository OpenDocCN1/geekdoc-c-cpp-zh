

```
System.IO
System.Threading
System.Threading.Tasks
System.Threading.Tasks.DataFlow
```

## 使用 Action Block

TPL Data Flow 的核心是数据块。这些块可以充当提供数据的源或接收数据的目标，或两者兼具。让我们从一个简单的示例开始，一个接收一些数据并将其写入控制台的数据块。以下代码片段定义了一个 ActionBlock，它接收字符串并将信息写入控制台。主方法在 while 循环中读取用户输入，并通过调用 Post 方法将读取的每个字符串发布到 ActionBlock。Post 方法将项目发布到 ActionBlock，该块异步处理消息传递，将信息写入控制台（代码文件 SimpleDataFlowSample/Program.cs）：

```
static void Main()
{
    var processInput = new ActionBlock<string>(s =>
    {
        Console.WriteLine($"user input: {s}");
    });

    bool exit = false;
    while (!exit)
    {
        string input = ReadLine();
        if (string.Compare(input, "exit", ignoreCase: true) == 0)
        {
            exit = true;
        }
        else
        {
            processInput.Post(input);
        }
    }
}
```

## 源块和目标块

当前示例中分配给 ActionBlock 的方法执行时，ActionBlock 使用任务并行执行。您可以通过检查任务和线程标识符并将这些写入控制台来验证这一点。每个块都实现了接口 IDataflowBlock，该接口包含返回 Task 的属性 Completion，以及方法 Complete 和 Fault。调用 Complete 方法后，块不再接受任何输入或产生任何更多输出。调用 Fault 方法会将块置于故障状态。

如前所述，一个块可以是源、目标，或两者兼具。在此示例中，ActionBlock 是目标块，因此实现了接口 ITargetBlock。ITargetBlock 派生自 IDataflowBlock，并除 IDataflowBlock 接口的成员外，还定义了 OfferMessage 方法。OfferMessage 发送可由块消耗的消息。比 OfferMessage 更易于使用的 API 是 Post 方法，它作为 ITargetBlock 接口的扩展方法实现。示例应用程序也使用了 Post 方法。

能够充当数据源的块实现了 ISourceBlock 接口。ISourceBlock 提供了除 IDataflowBlock 接口成员之外的方法，用于链接到目标块和消费消息。

BufferBlock 既充当源也充当目标，同时实现了 ISourceBlock 和 ITargetBlock。在下一个示例中，此 BufferBlock 用于同时发布消息和接收消息（代码文件 SimpleDataFlowSample/Program.cs）：

Producer 方法从控制台读取字符串，并通过调用 Post 方法将它们写入 BufferBlock：

```
public static void Producer()
{
    bool exit = false;
    while (!exit)
    {
        string input = ReadLine();
        if (string.Compare(input, "exit", ignoreCase: true) == 0)
        {
            exit = true;
        }
        else
        {
            s_buffer.Post(input);
        }
    }
}
```

Consumer 方法包含一个循环，通过调用 ReceiveAsync 方法从 BufferBlock 接收数据。ReceiveAsync 是 ISourceBlock 接口的扩展方法：

```
public static async Task ConsumerAsync()
{
    while (true)
    {
        string data = await s_buffer.ReceiveAsync();
        Console.WriteLine($"user input: {data}");
    }
}
```

现在，您只需启动生产者和消费者。您可以在 Main 方法中使用两个独立任务来完成此操作：

```
static void Main()
{
    Task t1 = Task.Run(() => Producer());
    Task t2 = Task.Run(async () => await ConsumerAsync());
    Task.WaitAll(t1, t2);
}
```

运行应用程序时，生产者任务从控制台读取数据，消费者接收数据并将其写入控制台。

## 连接块

本节通过连接多个块来创建管道。首先，创建三个块将使用的方法。GetFileNames 方法接收目录路径并生成以 .cs 扩展名结尾的文件名（代码文件 DataFlowSample/Program.cs）：

```
public static IEnumerable<string> GetFileNames(string path)
{
    foreach (var fileName in Directory.EnumerateFiles(path, "*.cs*"))
    {
        yield return fileName;
    }
}
```

LoadLines 方法接收文件名列表并生成文件的每一行：

```
public static IEnumerable<string> LoadLines(IEnumerable<string> fileNames)
{
    foreach (var fileName in fileNames)
    {
        using (FileStream stream = File.OpenRead(fileName))
        {
            var reader = new StreamReader(stream);
            string line = null;
            while ((line = reader.ReadLine()) != null)
            {
                //WriteLine($"LoadLines ({line})*");
                yield return line;
            }
        }
    }
}
```

第三个方法 GetWords 接收行集合，并逐行拆分它以生成返回单词列表：

```
public static IEnumerable<string> GetWords(IEnumerable<string> lines)
{
    foreach (var line in lines)
    {
        string[] words = line.Split(' ', ',', '.', ':', ';', '(', ')', '"', '-', '\'', '/');
        foreach (var word in words)
        {
            if (!string.IsNullOrEmpty(word))
                yield return word;
        }
    }
}
```

要创建管道，SetupPipeline 方法创建三个 TransformBlock 对象。TransformBlock 是使用委托转换源的源块和目标块。第一个 TransformBlock 被声明为将 string 转换为 IEnumerable<string>。转换由 GetFileNames 方法执行，该方法在传递给第一个块构造函数的 lambda 表达式中调用。同样，接下来的两个 TransformBlock 对象用于调用 LoadLines 和 GetWords 方法。

```
public static TargetBlock<string> SetupPipeline()
{
    var fileNamesForPath = new TransformBlock<string, IEnumerable<string>>(
        path => GetFileNames(path));

    var lines = new TransformBlock<IEnumerable<string>, IEnumerable<string>>(
        fileNames => LoadLines(fileNames));

    var words = new TransformBlock<IEnumerable<string>, IEnumerable<string>>(
        lines => GetWords(lines));
}
```

定义的最后一个块是 ActionBlock。此块之前已使用过，只是一个用于接收数据的目标块：

```
var display = new ActionBlock<IEnumerable<string>>(
    coll =>
    {
        foreach (var s in coll)
        {
            Console.WriteLine(s);
        }
    });
```

最后，块之间相互连接。fileNamesForPath 链接到 lines 块。fileNamesForPath 的结果传递给 lines 块。lines 块链接到 words 块，words 块链接到 display 块。最后，返回启动管道的块：

```
fileNamesForPath.LinkTo(lines);
lines.LinkTo(words);
words.LinkTo(display);
return fileNamesForPath;
```

Main 方法现在需要启动管道。通过调用 Post 方法传递目录，管道启动并最终将 C# 源代码中的单词写入控制台。在此，可以为管道启动多个请求，传递多个目录，并并行执行这些任务：

```
static void Main()
{
    var target = SetupPipeline();
    target.Post(@".");
    Console.ReadLine();
}
```

通过对 TPL Data Flow 库的简要介绍，您已了解使用此技术的主要方式。该库提供了更多功能，例如以不同方式处理数据的不同块。BroadcastBlock 允许将输入源传递到多个目标（例如，将数据写入文件并显示它），JoinBlock 将多个源连接到一个目标，BatchBlock 将输入批量处理为数组。使用 DataflowBlockOptions 选项可配置块，例如在单个任务中处理的最大项目数以及传递允许取消管道的取消令牌。通过链接，您还可以筛选消息，仅传递满足指定谓词的消息。

## 计时器

使用计时器，您可以重复调用方法。本节将介绍两个计时器：System.Threading 命名空间中的 Timer 类和用于 XAML 应用的 DispatcherTimer。

使用 System.Threading.Timer 类时，可以将要调用的方法作为构造函数的第一个参数传递。该方法必须满足 TimerCallback 委托的要求，该委托定义 void 返回类型和 object 参数。使用构造函数的第二个参数，可以传递任何对象，该对象随后在回调方法的 object 参数中接收。例如，可以传递 Event 对象以向调用方发出信号。第三个参数指定首次调用回调的时间跨度。使用最后一个参数，指定回调的重复间隔。如果计时器应仅触发一次，请将第四个参数设置为 -1。

如果在创建 Timer 对象后应更改计时器间隔，可以使用 Change 方法传递新值（代码文件 ThreadingSample/Program.cs）：

```
private static void ThreadingTimer()
{
    void TimerAction(object o) =>
        Console.WriteLine($"[{DateTime.Now:T}]");
    using (var t1 = new Timer(TimerAction, null,
        TimeSpan.FromSeconds(2), TimeSpan.FromSeconds(3)))
    {
        t1.Delay(15000).Wait();
    }
}
```

