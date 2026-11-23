
static void TimeAction(object o)
{
    Console.WriteLine("System.Threading.Timer ({0:T})", DateTime.Now);
}

The constructor of the Timer class from the System.Timers namespace requires only a time interval. The method that should be invoked after the interval is specified by the Elapsed event. This event requires a delegate of type ElapsedEventHandler, which requires object and ElapsedEventArgs parameters, as shown in the following example with the TimeAction method. The AutoReset property specifies whether the timer should be fired repeatedly. If you set this property to false, the event is raised once. Calling the Start method enables the timer to fire the events. Instead of calling the Start method, you can set the Enabled property to true. Behind the scenes, Start does nothing else. The Stop method sets the Enabled property to false to stop the timer:

```csharp
private static void TimersTimer()
{
    var t1 = new System.Timers.Timer(1000);
    t1.AutoReset = true;
    t1.Elapsed += TimeAction;
    t1.Start();
    Thread.Sleep(10000);
    t1.Stop();
    t1.Dispose();
}
```

```csharp
static void TimeAction(object sender, System.Timers.ElapsedEventArgs e)
{
    Console.WriteLine("System.Timers.Timer ({0:T})", e.SignalTime);
}
```

## DATA FLOW

The Parallel and Task classes, and Parallel LINQ, help a lot with data parallelism. However, these classes do not directly support dealing with data flow, transform data in parallel. For this Task Parallel Library Data Flow, or TPL Data Flow, can be used. This library must be installed as a NuGet package. This package includes the assembly System.Threading.Tasks.DataFlow with the namespace System.Threading.Tasks.DataFlow.

> NOTE Installation of NuGet Packages is discussed in Chapter 17, “Visual Studio.”

### Using an Action Block

The heart of TPL Data Flow are data blocks. These blocks can act as a source to offer some data or a target to receive data, or both. Let’s start with a simple example, a data block that receives some data and writes it to the console. The following code snippet defines an ActionBlock that receives a string and writes information to the console. The main method reads user input within a while loop, and posts every string read to the ActionBlock by calling the Post method. The Post method posts an item to the ActionBlock, which deals with the message asynchronously, writing the information to the console:

```csharp
static void Main()
{
    var processInput = new ActionBlock<string>(s =>
    {
        Console.WriteLine("user input: {0}", s);
    });

    bool exit = false;
    while (!exit)
    {
        string input = Console.ReadLine();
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

### Source and Target Blocks

When the method assigned to the ActionBlock from the previous example executes, the ActionBlock uses a task to do the execution in parallel. You could verify this by checking the task and thread identifiers, and writing these to the console. Every block implements the interface IDataflowBlock, which contains the property Completion, which returns a Task, and the methods Complete and Fault. Invoking the Complete method, the block no longer accepts any input or produces any more output. Invoking the Fault method puts the block into a faulting state.

As mentioned earlier, a block can be either a source or a target, or both. In this case, the ActionBlock is a target block and thus implements the interface ITargetBlock. ITargetBlock derives from IDataflowBlock and defines the OfferMessage method, in addition to the members of the IDataBlock interface. OfferMessage sends a message that can be consumed by the block. An easier to use API than OfferMessage is the Post method, which is implemented as an extension method for the ITargetBlock interface. The Post method was also used by the sample application.

The ISourceBlock interface is implemented by blocks that can act as a data source. ISourceBlock offers methods in addition to the members of the IDataflowBlock interface to link to a target block and to consume messages.

The BufferBlock acts both as a source and a target, implementing both ISourceBlock and ITargetBlock. In the next example, this BufferBlock is used to both post messages and receive messages:

```csharp
static BufferBlock<string> buffer = new BufferBlock<string>();
```

The Producer method reads strings from the console and writes them to the BufferBlock by invoking the Post method:

```csharp
static void Producer()
{
    bool exit = false;
    while (!exit)
    {
        string input = Console.ReadLine();
        if (string.Compare(input, "exit", ignoreCase: true) == 0)
        {
            exit = true;
        }
        else
        {
            buffer.Post(input);
        }
    }
}
```

The Consumer method contains a loop to receive data from the BufferBlock by invoking the ReceiveAsync method. ReceiveAsync is an extension method for the ISourceBlock interface:

```csharp
static async void Consumer()
{
    while (true)
    {
        string data = await buffer.ReceiveAsync();
        Console.WriteLine("user input: {0}", data);
    }
}
```

Now, you just need to start the producer and consumer. This is done with two independent tasks in the Main method:

```csharp
static void Main()
{
    Task t1 = Task.Run(() => Producer());
    Task t2 = Task.Run(() => Consumer());
    Task.WaitAll(t1, t2);
}
```

Running the application, the producer task reads data from the console, and the consumer receives the data to write it to the console.

### Connecting Blocks

This section creates a pipeline by connecting multiple blocks. First, three methods are created that will be used by the blocks. The GetFileNames method receives a directory path and yields the filenames that end with the .cs extension:

```csharp
static IEnumerable<string> GetFileNames(string path)
{
    foreach (var fileName in Directory.EnumerateFiles(path, "*.cs"))
    {
        yield return fileName;
    }
}
```

The LoadLines method receives a list of filenames and yields every line of the files:

```csharp
static IEnumerable<string> LoadLines(IEnumerable<string> fileNames)
{
    foreach (var fileName in fileNames)
    {
        using (FileStream stream = File.OpenRead(fileName))
        {
            var reader = new StreamReader(stream);
            string line = null;
            while ((line = reader.ReadLine()) != null)
            {
                // Console.WriteLine("loadLines {0}", line);
                yield return line;
            }
        }
    }
}
```

The third method, GetWords, receives the lines collection and splits it up line by line to yield return a list of words:

```csharp
static IEnumerable<string> GetWords(IEnumerable<string> lines)
{
    foreach (var line in lines)
    {
        string[] words = line.Split(' ', '?', '!', '(', ')', '{', '}', '[', ']', '.', ',', ';', ':');
        foreach (var word in words)
        {
            if (string.IsNullOrEmpty(word))
                yield return word;
        }
    }
}
```

To create the pipeline, the SetupPipeline method creates three TransformBlock objects. The TransformBlock is a source and target block that transforms the source by using a delegate. The first TransformBlock is declared to transform a string to IEnumerable<string>. The transformation is done by the GetFileNames method that is invoked within the Lambda expression passed to the constructor of the first block. Similarly, the next two TransformBlock objects are used to invoke the LoadLines and GetWords methods:

```csharp
static ITargetBlock<string> SetupPipeline()
{
    var fileNamesForPath = new TransformBlock<string, IEnumerable<string>>(
        path =>
        {
            return GetFileNames(path);
        });

    var lines = new TransformBlock<IEnumerable<string>, IEnumerable<string>>(
        fileNames =>
        {
            return LoadLines(fileNames);
        });

    var words = new TransformBlock<IEnumerable<string>, IEnumerable<string>>(
        lines2 =>
        {
            return GetWords(lines2);
        });
```

The last block defined is an ActionBlock. This block has been used before and is just a target block to receive data:

```csharp
var display = new ActionBlock<IEnumerable<string>>(
    coll =>
    {
        foreach (var s in coll)
            Console.WriteLine(s);
    });
```
