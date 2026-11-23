```
{
    Document doc = null;
    lock (this)
    {
        doc = documentQueue.Dequeue();
        return doc;
    }
}

public bool IsDocumentAvailable
{
    get
    {
        return documentQueue.Count > 0;
    }
}
```

The class ProcessDocuments processes documents from the queue in a separate task. The only method that can be accessed from the outside is Start. In the Start method, a new task is instantiated. A ProcessDocuments object is created to starting the task, and the Run method is defined as the start method of the task. The StartNew method of the TaskFactory (which is accessed from the static Factory property of the Task class) requires a delegate Action parameter where the address of the Run method can be passed to. The StartNew method of the TaskFactory immediately starts the task.

With the run method of the ProcessDocuments class, an endless loop is defined. Within this loop, the property IsDocumentAvailable is used to determine whether there is a document in the queue. If so, the document is taken from the DocumentManager and processed. Processing in this example is writing information only to the console. In a real application, the document could be written to a file, written to the database, or sent across the network (code file QueueSample/ProcessDocuments.cs):

```
public class ProcessDocuments
{
    public static void Start(DocumentManager dm)
    {
        Task.Factory.StartNew(new ProcessDocuments(dm).Run);
    }

    protected ProcessDocuments(DocumentManager dm)
    {
        if (dm == null)
            throw new ArgumentNullException("dm");
        documentManager = dm;
    }

    private DocumentManager documentManager;

    protected void Run()
    {
        while (true)
        {
            if (documentManager.IsDocumentAvailable)
            {
                Document doc = documentManager.GetDocument();
                Console.WriteLine("Processing document '{0}', doc.Title);
                Thread.Sleep(new Random().Next(20));
            }
        }
    }
}
```