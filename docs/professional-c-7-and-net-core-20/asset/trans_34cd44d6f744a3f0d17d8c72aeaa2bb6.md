
### 第 1 阶段

读取文件名

### 第 2 阶段

加载内容

### 第 3 阶段

处理内容

### 图 11-1

传输内容

添加颜色

显示内容

### 图 11-2

Info 类表示由管道维护的项目（代码文件 PipelineSample/Info.cs）：

```csharp
public class Info
{
    public Info(string word, int count)
    {
        Word = word;
        Count = count;
    }

    public string Word { get; }
    public int Count { get; }

    public override string ToString() => $"{Count} times: {Word}";
}
```

PipelineSample 使用以下命名空间：

- System
- System.Collections.Generic
- System.Collections.Concurrent
- System.IO
- System.Linq
- System.Threading.Tasks

查看此示例应用程序的代码，完整的管道在方法 StartPipeline() 中进行管理。在此，集合被实例化并传递给管道的各个阶段。第一个阶段由 ReadFileNamesAsync 处理，第二和第三阶段 LoadContentAsync 和 ProcessContentAsync 同时运行。然而，第四阶段只能在前三个阶段完成后才能启动（代码文件 PipelineSample/Program.cs）：

```csharp
public static async Task StartPipelineAsync()
{
    var fileNames = new BlockingCollection<string>();
    var lines = new BlockingCollection<string>();
    var words = new ConcurrentDictionary<string, int>();
    var items = new BlockingCollection<Info>();
    var coloredItems = new BlockingCollection<Info>();
    Task t1 = PipelineStages.ReadFileNamesAsync(".", ".", ".", fileNames);
    Task t2 = PipelineStages.LoadContentAsync(fileNames, lines);
    ConsoleHelper.WriteLine("started stage 2");
    Task t3 = PipelineStages.ProcessContentAsync(lines, words);
    Task t4 = PipelineStages.TransferContentAsync(words, items);
    ConsoleHelper.WriteLine("stages 1, 2, 3 completed");
    Task t5 = PipelineStages.AddColorAsync(items, coloredItems);
    Task t6 = PipelineStages.ShowContentAsync(coloredItems);
    ConsoleHelper.WriteLine("stages 4, 5, 6 started");
    await Task.WhenAll(t4, t5, t6);
    ColoredConsole.WriteLine("all stages finished");
}
```

> 注意 此示例应用程序使用任务以及 async 和 await 关键字，这些内容在第 15 章中有详细说明。您可以在第 21 章中阅读有关线程、任务和同步的更多信息。文件 I/O 在第 22 章“文件和流”中讨论。

该示例使用 ColoredConsole 类将信息写入控制台。该类提供了一种简单的方法来更改控制台输出的颜色，并使用同步来避免返回错误颜色的输出（代码文件 PipelineSample/ColoredConsole.cs）：

```csharp
public static class ColoredConsole
{
    private static object syncOutput = new object();
    private static void WriteLine(string message)
    {
        lock (syncOutput)
        {
            Console.WriteLine(message);
        }
    }
    public static void WriteLine(string message, string color)
    {
        lock (syncOutput)
        {
            Console.ForegroundColor = (ConsoleColor)Enum.Parse(
                typeof(ConsoleColor), color);
            Console.WriteLine(message);
            Console.ResetColor();
        }
    }
}
```

## 使用 BlockingCollection

让我们深入了解管道的第一个阶段。ReadFilenamesAsync 接收一个 BlockingCollection<T>，用于写入其输出。此方法的实现使用枚举器遍历指定目录及其子目录中的 C# 文件。文件名使用 Add 方法添加到 BlockingCollection<T> 中。添加文件名完成后，会调用 CompleteAdding 方法，以通知所有读取器不要等待集合中的任何其他项目（代码文件 PipelineSample/PipelineStages.cs）：

```csharp
public static class PipelineStages
{
    public static Task ReadFilenamesAsync(string path,
        BlockingCollection<string> output)
    {
        return Task.Factory.StartNew(() =>
        {
            foreach (string fileName in Directory.EnumerateFiles(path, "*.cs",
                SearchOption.AllDirectories))
            {
                output.Add(fileName);
                ColoredConsole.WriteLine($"stage 1: added {fileName}");
            }
            output.CompleteAdding();
        }, TaskCreationOptions.LongRunning);
    }
    // ...
}
```

> 注意 如果读取器在写入器添加项目的同时从 BlockingCollection<T> 读取，则调用 CompleteAdding 方法非常重要。否则，读取器将在 foreach 循环中等待更多项目到达。

下一个阶段是读取文件并将其内容添加到另一个集合，这是通过 LoadContentAsync 方法完成的。该方法使用输入集合传递的文件名，打开文件，并将文件的所有行添加到输出集合。使用 foreach 循环时，会使用输入阻塞集合调用 GetConsumingEnumerable 方法来遍历项目。可以直接使用 input 变量而不调用 GetConsumingEnumerable，但这只会遍历集合的当前状态，而不会遍历之后添加的项目。

```csharp
public static async Task LoadContentAsync(BlockingCollection<string> input,
    BlockingCollection<string> output)
{
    foreach (var filename in input.GetConsumingEnumerable())
    {
        using (FileStream stream = File.OpenRead(filename))
        {
            var reader = new StreamReader(stream);
            string line = null;
            while ((line = await reader.ReadLineAsync()) != null)
            {
                output.Add(line);
                ColoredConsole.WriteLine($"Stage 2: added [{line}]");
            }
        }
    }
    output.CompleteAdding();
}
```

> 注意 如果读取器在集合被填充的同时读取该集合，则需要使用 GetConsumingEnumerable 方法获取阻塞集合的枚举器，而不是直接遍历集合。

## 使用 ConcurrentDictionary

第 3 阶段在 ProcessContentAsync 方法中实现。该方法从输入集合获取行，然后将单词拆分并筛选到输出字典中。AddOrUpdate 方法是 ConcurrentDictionary 类型的方法。如果键尚未添加到字典，则第二个参数定义应设置的值。如果键已在字典中可用，则 updateValueFactory 参数定义值应如何更改。在此示例中，现有值仅递增 1：

```csharp
public static Task ProcessContentAsync(BlockingCollection<string> input,
    ConcurrentDictionary<string, int> output)
{
    return Task.Factory.StartNew(() =>
    {
        foreach (var line in input.GetConsumingEnumerable())
        {
            string[] words = line.Split(' ', ',', '.', '\t', '!', '(', ')', ':', ';',
                '?', '"');
            foreach (var word in words.Where(w => !string.IsNullOrEmpty(w)))
            {
                output.AddOrUpdate(key: word, addValue: 1,
                    updateValueFactory: (s, i) => ++i);
                ColoredConsole.WriteLine($"stage 3: added {word}");
            }
        }
    }, TaskCreationOptions.LongRunning);
}
```

运行带有前三个阶段的应用程序，您将看到类似以下的输出，其中各阶段交错运行：

- 阶段 3：已添加 DisplayBits
- 阶段 3：已添加 bits2
- 阶段 3：已添加 Write
- 阶段 3：已添加
- 阶段 3：已添加 bits1_Or
- 阶段 2：已添加 DisplayBits(bits2);
- 阶段 2：已添加 Write(" and ");
- 阶段 2：已添加 DisplayBits(bits1);
- 阶段 2：已添加 WriteLine();
- 阶段 2：已添加 DisplayBits(bits2);

## 完成管道

完成前三个阶段后，接下来的三个阶段可以再次并行运行。
TransferContentAsync 从字典获取数据，将其转换为 Info 类型，并将其放入输出 BlockingCollection<> 中（代码文件 PipelineSample/PipelineStages.cs）：

```csharp
public static Task TransferContentAsync(
    ConcurrentDictionary<string, int> input,
    BlockingCollection<Info> output)
{
    return Task.Factory.StartNew(() =>
    {
        foreach (var word in input.Keys)
        {
            if (input.TryGetValue(word, out int value))
            {
                var info = new Info { Word = word, Count = value };
                output.Add(info);
                ColoredConsole.WriteLine($"stage 4: added {info}");
            }
        }
        output.CompleteAdding();
    }, TaskCreationOptions.LongRunning);
}
```

管道阶段 AddColorAsync 根据 Count 属性的值设置 Info 类型的 Color 属性：

```csharp
public static Task AddColorAsync(BlockingCollection<Info> input,
    BlockingCollection<Info> output)
{
    return Task.Factory.StartNew(() =>
    {
        foreach (var item in input.GetConsumingEnumerable())
        {
            if (item.Count > 40)
            {
                item.Color = "Red";
            }
            else if (item.Count > 20)
            {
                item.Color = "Yellow";
            }
        }
    });
}
```
