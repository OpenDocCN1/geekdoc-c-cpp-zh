

    return doc;
}
public bool IsDocumentAvailable => _documentQueue.Count > 0;
}

ProcessDocuments 类在单独的任务中处理队列中的文档。从外部可以访问的唯一方法是 Start。在 Start 方法中，会实例化一个新任务。会创建一个 ProcessDocuments 对象来启动任务，并将 Run 方法定义为任务的启动方法。TaskFactory 的 StartNew 方法（通过 Task 类的静态 Factory 属性访问）需要一个委托 Action 参数，可以将 Run 方法的地址传递给它。TaskFactory 的 StartNew 方法会立即启动任务。

```csharp
public class ProcessDocuments
{
    public static Task Start(DocumentManager dm) =>
        Task.Run(new ProcessDocuments(dm).Run);

    protected ProcessDocuments(DocumentManager dm) =>
        _documentManager = dm ?? throw new ArgumentNullException(nameof(dm));

    private DocumentManager _documentManager;

    protected async Task Run()
    {
        while (true)
        {
            if (_documentManager.IsDocumentAvailable)
            {
                Document doc = _documentManager.GetDocument();
                Console.WriteLine($"Processing document {doc.Title}");
                await Task.Delay(new Random().Next(20));
            }
        }
    }
}
```

在应用程序的 Main 方法中，会实例化一个 DocumentManager 对象并启动文档处理任务。然后创建 1,000 个文档并将其添加到 DocumentManager 中（代码文件 QueueSample/Program.cs）：

```csharp
public class Program
{
    public static async Task Main()
    {
        var dm = new DocumentManager();
        Task processDocuments = ProcessDocuments.Start(dm);
        // Create documents and add them to the DocumentManager
        for (int i = 0; i < 1000; i++)
        {
            var doc = new Document($"Doc {i.ToString()}", "content");
            dm.AddDocument(doc);
            Console.WriteLine($"Added document {doc.Title}");
            await Task.Delay(new Random().Next(20));
        }
        await processDocuments;
        Console.ReadLine();
    }
}
```

> 注意 在 QueueSample 中，Main 方法被声明为返回 Task。此功能至少需要 C# 7.1。有关异步 Main 方法的更多信息，请参阅第 15 章“异步编程”。

启动应用程序后，文档会被添加到队列中并从中移除，输出类似如下。

- 已添加文档：Doc 279
- 正在处理文档：Doc 236
- 已添加文档：Doc 280
- 正在处理文档：Doc 237
- 已添加文档：Doc 281
- 正在处理文档：Doc 238
- 已添加文档：Doc 282
- 正在处理文档：Doc 239
- 正在处理文档：Doc 240
- 正在处理文档：Doc 241
- 已添加文档：Doc 282
- 正在处理文档：Doc 242
- 已添加文档：Doc 242
- 正在处理文档：Doc 243

使用示例应用程序中所述任务的实际场景可能是一个处理通过 Web API 服务接收的文档的应用程序。

## 堆栈

堆栈是另一种与队列非常相似的容器。你只需使用不同的方法来访问堆栈。最后添加到堆栈的项目会被先读取，因此堆栈是一个后进先出（LIFO）容器。

图 10-2 显示了堆栈的表示，其中 Push 方法将项目添加到堆栈，Pop 方法获取最后添加的项目。

![](img/f39ef1cbdb002552be11a83e02969baf_338_0.png)

图 10-2

与 Queue<T> 类一样，Stack<T> 类实现了 IEnumerable<T> 和 ICollection 接口。

Stack<T> 类的成员列在下表中。

| Stack<T> 选定成员 | 说明 |
| :--- | :--- |
| Count | 返回堆栈中的项目数。 |
| Push | 将项目添加到堆栈顶部。 |
| Pop | 从堆栈顶部移除并返回一个项目。如果堆栈为空，则引发 InvalidOperationException 类型的异常。 |
| Peek | 返回堆栈顶部的一个项目，但不移除该项目。 |
| Contains | 检查项目是否在堆栈中，如果存在则返回 true。 |

在此示例中，使用 Push 方法向堆栈添加三个项目。使用 foreach 方法，通过 IEnumerable 接口遍历所有项目。堆栈的枚举器不会移除项目；它只是逐个返回项目（代码文件 StackSample/Program.cs）：

```csharp
var alphabet = new Stack<char>();
alphabet.Push('A');
alphabet.Push('B');
alphabet.Push('C');
foreach (char item in alphabet)
{
    Console.Write(item);
}
Console.WriteLine();
```

因为项目是按从最后添加到第一个的顺序读取的，因此会产生以下结果：

CBA

使用枚举器读取项目不会更改项目的状态。使用 Pop 方法，读取的每个项目也会从堆栈中移除。这样，你可以使用 while 循环遍历集合，并验证 Count 属性以查看项目是否仍然存在：

```csharp
var alphabet = new Stack<char>();
alphabet.Push('A');
alphabet.Push('B');
alphabet.Push('C');
alphabet.Push('C');
Console.Write("First iteration: ");
foreach (char item in alphabet)
{
    Console.Write(item);
}
Console.WriteLine();
Console.Write("Second iteration: ");
while (alphabet.Count > 0)
{
    Console.Write(alphabet.Pop());
}
Console.WriteLine();
```

结果会输出两次 CBA——每次迭代一次。第二次迭代后，堆栈为空，因为第二次迭代使用了 Pop 方法：

第一次迭代：CBA
第二次迭代：CBA

## 链表

LinkedList<T> 是一个双向链表，其中一个元素引用下一个元素和前一个元素，如图 10-3 所示。这样，你可以通过移动到下一个元素轻松向前遍历完整列表，或通过移动到前一个元素向后遍历。

![](img/f39ef1cbdb002552be11a83e02969baf_340_0.png)

图 10-3

链表的优点是，如果在列表中的任何位置插入项目，链表速度非常快。插入项目时，只需更改前一项的 Next 引用和下一项的 Previous 引用，使其引用插入的项目。使用 List<T> 类时，插入元素后，所有后续元素都必须移动。

当然，链表也有缺点。链表中的项目只能逐个访问。查找列表中间或末尾的某个项目需要很长时间。

链表不能仅在列表中存储项目，除了每个项目外，链表还必须包含有关下一项和前一项的信息。这就是为什么 LinkedList<T> 包含 LinkedListNode<T> 类型的项目。使用 LinkedListNode<T> 类，你可以访问列表中的下一项和前一项。LinkedListNode<T> 类定义了 List、Next、Previous 和 Value 属性。List 属性返回与节点关联的 LinkedList<T> 对象。Next 和 Previous 用于遍历列表并访问下一项或前一项。Value 返回与节点关联的项目。Value 的类型为 T。

LinkedList<T> 类本身定义了用于访问列表第一项（First）和最后一项（Last）的成员，用于在特定位置插入项目（AddAfter、AddBefore、AddFirst、AddLast），用于从特定位置移除项目（Remove、RemoveFirst、RemoveLast），以及用于查找元素（搜索可从列表开头（Find）或结尾（FindLast）开始）。

用于演示链表的示例应用程序将链表与列表一起使用。链表包含与队列示例中的文档，但文档有额外的关联优先级。文档将根据优先级在链表内排序。如果多个文档具有相同的优先级，则元素将根据文档插入的时间进行排序。

图 10-4 描述了示例应用程序的集合。LinkedList<Document> 是包含所有 Document 对象的链表。图中显示了文档的标题和优先级。标题指示文档添加到列表的时间。第一个添加的文档标题为“One”，第二个文档标题为“Two”，以此类推。可以看到，文档 One 和 Four 具有相同的优先级 8，但因为 One 在 Four 之前添加，所以它在列表中更靠前。

