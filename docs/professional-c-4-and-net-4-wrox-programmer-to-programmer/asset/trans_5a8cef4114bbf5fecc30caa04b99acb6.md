

图 10-1 显示了队列中的项目。Enqueue() 方法将项目添加到队列的一端；项目在队列的另一端通过 Dequeue() 方法读取和移除。再次调用 Dequeue() 方法将从队列中移除下一个项目。

![](img/70ec1e507fa16a933b9a183760a019c9_298_0.png)

Queue<T> 类的方法在下表中描述。

| 选定的 QUEUE<T> 成员 | 描述 |
|---|---|
| Count | Count 属性返回队列中的项目数。 |
| Enqueue() | Enqueue() 方法将一个项目添加到队列末尾。 |
| Dequeue() | Dequeue() 方法从队列头部读取并移除一个项目。如果在调用 Dequeue() 方法时队列中没有更多项目，则会引发类型为 InvalidOperationException 的异常。 |
| Peek() | Peek() 方法从队列头部读取一个项目，但不移除该项目。 |
| TrimExcess() | TrimExcess() 调整队列的容量。Dequeue() 方法从队列中移除项目，但不会调整队列的容量。要消除队列开头的空项目，请使用 TrimExcess() 方法。 |

创建队列时，可以使用与 List<T> 类型相似的构造函数。默认构造函数创建一个空队列，但也可以使用构造函数指定容量。当项目添加到队列中时，如果未定义容量，容量会增加以容纳 4、8、16 和 32 个项目。与 List<T> 类类似，容量始终根据需要翻倍。非泛型 Queue 类的默认构造函数不同，因为它创建一个包含 32 个空项目的初始数组。通过构造函数重载，还可以传递任何实现 IEnumerable<T> 接口的其他集合，该集合会被复制到队列中。

演示 Queue<T> 类用法的示例应用程序是一个文档管理应用程序。一个线程用于将文档添加到队列，另一个线程从队列中读取文档并对其进行处理。

队列中存储的项目类型为 Document。Document 类定义了标题和内容：

```csharp
public class Document
{
    public string Title { get; private set; }
    public string Content { get; private set; }

    public Document(string title, string content)
    {
        this.Title = title;
        this.Content = content;
    }
}
```

DocumentManager 类是围绕 Queue<T> 类的一个薄层封装。DocumentManager 类定义了如何处理文档：使用 AddDocument() 方法将文档添加到队列，以及使用 GetDocument() 方法从队列中获取文档。

在 AddDocument() 方法内部，文档通过使用 Enqueue() 方法被添加到队列末尾。GetDocument() 内部使用 Dequeue() 方法读取队列中的第一个文档。因为多个线程可以并发访问 DocumentManager，所以对队列的访问通过 lock 语句进行锁定。

![](img/70ec1e507fa16a933b9a183760a019c9_299_0.png)

IsDocumentAvailable 是一个只读的布尔属性，如果队列中有文档则返回 true，否则返回 false：

```csharp
public class DocumentManager
{
    private readonly Queue<Document> documentQueue = new Queue<Document>();

    public void AddDocument(Document doc)
    {
        lock (this)
        {
            documentQueue.Enqueue(doc);
        }
    }

    public Document GetDocument()
    {
        Document doc = null;
        lock (this)
        {
            doc = documentQueue.Dequeue();
        }
        return doc;
    }

    public bool IsDocumentAvailable
    {
        get
        {
            return documentQueue.Count > 0;
        }
    }
}
```

代码片段 QueueSample/DocumentManager.cs

ProcessDocuments 类在单独的线程中处理队列中的文档。从外部可以访问的唯一方法是 Start()。在 Start() 方法中，会实例化一个新线程。创建一个 ProcessDocuments 对象来启动线程，并将 Run() 方法定义为线程的启动方法。ThreadStart 是一个委托，引用线程要启动的方法。创建 Thread 对象后，通过调用 Thread.Start() 方法启动线程。

使用 ProcessDocuments 类的 Run() 方法定义了一个无限循环。在此循环中，使用属性 IsDocumentAvailable 来查看队列中是否有文档。如果队列中有文档，则从 DocumentManager 中获取该文档并对其进行处理。此处的处理仅是将信息写入控制台。在实际应用程序中，文档可以写入文件、写入数据库或通过网络发送：

```csharp
public class ProcessDocuments
{
    public static void Start(DocumentManager dm)
    {
        new Thread(new ProcessDocuments(dm).Run).Start();
    }

    protected ProcessDocuments(DocumentManager dm)
    {
        documentManager = dm;
    }

    private DocumentManager documentManager;

    protected void Run()
    {
        while (true)
        {
            if (documentManager.IsDocumentAvailable)
            {
                Document doc = DocumentManager.GetDocument();
                Console.WriteLine("Processing document {0}", doc.Title);
            }
            Thread.Sleep(new Random().Next(20));
        }
    }
}
```

在应用程序的 Main() 方法中，会实例化一个 DocumentManager 对象，并启动文档处理线程。然后创建 1,000 个文档并将其添加到 DocumentManager：

```csharp
class Program
{
    static void Main()
    {
        var dm = new DocumentManager();
        ProcessDocuments.Start(dm);

        // Create documents and add them to the DocumentManager
        for (int i = 0; i < 1000; i++)
        {
            Document doc = new Document("Doc " + i.ToString(), "content");
            dm.AddDocument(doc);
            Console.WriteLine("Added document {0}", doc.Title);
            Thread.Sleep(new Random().Next(20));
        }
    }
}
```

启动应用程序时，文档会被添加到队列中并从中移除，你会得到类似于以下的输出：

```
Added document Doc 279
Processing document Doc 236
Added document Doc 280
Adding document Doc 237
Adding document Doc 281
Added document Doc 282
Processing document Doc 238
Processing document Doc 239
Processing document Doc 240
Adding document Doc 241
Added document Doc 283
Processing document Doc 242
Processing document Doc 241
Added document Doc 284
Processing document Doc 243
```

使用示例应用程序描述的任务的实际场景可以是一个处理通过 Web 服务接收的文档的应用程序。

## 堆栈

堆栈是另一种与队列非常相似的容器。你只需使用不同的方法来访问堆栈。最后添加到堆栈的项目会先被读取。堆栈是一个后进先出（LIFO）容器。

图 10-2 显示了堆栈的表示，其中 Push() 方法将项目添加到堆栈，Pop() 方法获取最后添加的项目。

![](img/70ec1e507fa16a933b9a183760a019c9_301_0.png)

与 Queue<T> 类类似，Stack<T> 类实现了 IEnumerable<T> 和 ICollection 接口。

Stack<T> 类的成员列在下表中。

| 选定的 STACK<T> 成员 | 描述 |
|---|---|
| Count | Count 属性返回堆栈中的项目数。 |
| Push() | Push() 方法将一个项目添加到堆栈顶部。 |
| Pop() | Pop() 方法从堆栈顶部移除并返回一个项目。如果堆栈为空，则会引发类型为 InvalidOperationException 的异常。 |
| Peek() | Peek() 方法返回堆栈顶部的一个项目，但不移除该项目。 |
| Contains() | Contains() 方法检查某个项目是否在堆栈中，如果存在则返回 true。 |

在此示例中，使用 Push() 方法向堆栈添加三个项目。使用 foreach 语句，通过 IEnumerable 接口遍历所有项目。堆栈的枚举器不会移除项目；它只是逐个返回项目：

```csharp
var alphabet = new Stack<char>();
alphabet.Push('A');
alphabet.Push('B');
alphabet.Push('C');
foreach (char item in alphabet)
```

