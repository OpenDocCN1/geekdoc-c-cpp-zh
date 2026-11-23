
Figure 10-1 shows the items of the queue. The Enqueue() method adds items to one end of the queue; the items are read and removed at the other end of the queue with the Dequeue() method. Invoking the Dequeue() method once more removes the next item from the queue.

![](img/70ec1e507fa16a933b9a183760a019c9_298_0.png)

Methods of the Queue<T> class are described in the following table.

| SELECTED QUEUE<T> MEMBERS | DESCRIPTION |
|---|---|
| Count | The property Count returns the number of items in the queue. |
| Enqueue() | The Enqueue() method adds an item to the end of the queue. |
| Dequeue() | The Dequeue() method reads and removes an item from the head of the queue. If there are no more items in the queue when the Dequeue() method is invoked, an exception of type InvalidOperationException is thrown. |
| Peek() | The Peek() method reads an item from the head of the queue but does not remove the item. |
| TrimExcess() | TrimExcess() resizes the capacity of the queue. The Dequeue() method removes items from the queue, but it doesn't resize the capacity of the queue. To get rid of the empty items at the beginning of the queue, use the TrimExcess() method. |

When creating queues, you can use constructors similar to those used with the List<T> type. The default constructor creates an empty queue, but you can also use a constructor to specify the capacity. As items are added to the queue, the capacity is increased to hold 4, 8, 16, and 32 items if the capacity is not defined. Similarly to the List<T> class, the capacity is always doubled as required. The default constructor of the non-generic Queue class is different, because it creates an initial array of 32 empty items. With an overflow of the constructor, you can also pass any other collection that implements the IEnumerable<T> interface that is copied to the queue.

The sample application that demonstrates the use of the Queue<T> class is a document management application. One thread is used to add documents to the queue, and another thread reads documents from the queue and processes them.

The items stored in the queue are of type Document. The Document class defines a title and content:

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

The DocumentManager class is a thin layer around the Queue<T> class. The class DocumentManager defines how to handle documents: adding documents to the queue with the AddDocument() method, and getting documents from the queue with the GetDocument() method.

Inside the AddDocument() method, the document is added to the end of the queue by using the Enqueue() method. The first document from the queue is read with the Dequeue() method inside GetDocument(). Because multiple threads can access the DocumentManager concurrently, access to the queue is locked with the lock statement.

![](img/70ec1e507fa16a933b9a183760a019c9_299_0.png)

IsDocumentAvailable is a read-only Boolean property that returns true if there are documents in the queue, and false if not:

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

code snippet QueueSample/DocumentManager.cs

The class ProcessDocuments processes documents from the queue in a separate thread. The only method that can be accessed from the outside is Start(). In the Start() method, a new thread is instantiated. A ProcessDocuments object is created for starting the thread, and the Run() method is defined as the start method of the thread. ThreadStart is a delegate that references the method to be started by the thread. After creating the Thread object, the thread is started by calling the method Thread.Start().

With the Run() method of the ProcessDocuments class, an endless loop is defined. Within this loop, the property IsDocumentAvailable is used to see if there is a document in the queue. If there is a document in the queue, the document is taken from the DocumentManager and processed. Processing here is writing information only to the console. In a real application, the document could be written to a file, written to the database, or sent across the network:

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

In the Main() method of the application, a DocumentManager object is instantiated, and the document processing thread is started. Then 1,000 documents are created and added to the DocumentManager:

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

When you start the application, the documents are added to and removed from the queue, and you get output similar to the following:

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

A real-life scenario doing the task described with the sample application can be an application that processes documents received with a Web service.

## STACK

A stack is another container that is very similar to the queue. You just use different methods to access the stack. The item that is added last to the stack is read first. The stack is a last-in, first-out (LIFO) container.

Figure 10-2 shows the representation of a stack where the Push() method adds an item to the stack, and the Pop() method gets the item that was added last.

![](img/70ec1e507fa16a933b9a183760a019c9_301_0.png)

Similar to the Queue<T> class, the Stack<T> class implements the interfaces IEnumerable<T> and ICollection.

Members of the Stack<T> class are listed in the following table.

| SELECTED STACK<T> MEMBERS | DESCRIPTION |
|---|---|
| Count | The property Count returns the number of items in the stack. |
| Push() | The Push() method adds an item on top of the stack. |
| Pop() | The Pop() method removes and returns an item from the top of the stack. If the stack is empty, an exception of type InvalidOperationException is thrown. |
| Peek() | The Peek() method returns an item from the top of the stack but does not remove the item. |
| Contains() | The Contains() method checks whether an item is in the stack and returns true if it is. |

In this example, three items are added to the stack with the Push() method. With the foreach method, all items are iterated using the IEnumerable interface. The enumerator of the stack does not remove the items; it just returns item by item:

```csharp
var alphabet = new Stack<char>();
alphabet.Push('A');
alphabet.Push('B');
alphabet.Push('C');
foreach (char item in alphabet)
```
