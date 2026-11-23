
![](img/f39ef1cbdb002552be11a83e02969baf_341_0.png)

## FIGURE 10-4

When new documents are added to the linked list, they should be added after the last document that has the same priority. The LinkedList<Document> collection contains elements of type LinkedListNode<Document>. The class LinkedListNode<T> adds Next and Previous properties to walk from one node to the next. For referencing such elements, the List<T> is defined as List<LinkedListNode<Document>>. For fast access to the last document of every priority, the collection List<LinkedListNode<Document>> contains up to 10 elements, each referencing the last document of every priority. In the upcoming discussion, the reference to the last document of every priority is called the priority node.

Using the previous example, the Document class is extended to contain the priority, which is set with the constructor of the class (code file LinkedListSample/Document.cs):

```
public class Document
{
    public string Title { get; }
    public string Content { get; }
    public byte Priority { get; }
    public Document(string title, string content, byte priority)
    {
        Title = title;
        Content = content;
        Priority = priority;
    }
}
```

The heart of the solution is the PriorityDocumentManager class. This class is very easy to use. With the public interface of this class, new Document elements can be added to the linked list, the first document can be retrieved, and for testing purposes it also has a method to display all elements of the collection as they are linked in the list.

The class PriorityDocumentManager contains two collections. The collection of type LinkedList<Document> contains all documents. The collection of type List<LinkedListNode<Document>> contains references of up to 10 elements that are entry points for adding new documents with a specific priority. Both collection variables are initialized with the constructor of the class PriorityDocumentManager. The list collection is also initialized with null (code file LinkedListSample/PriorityDocumentManager.cs):

```
public class PriorityDocumentManager
{
    private readonly LinkedList<Document> _documentList;
    // priorities 0..9
    private readonly List<LinkedListNode<Document>> _priorityNodes;
    public PriorityDocumentManager()
    {
        _documentList = new LinkedList<Document>();
        _priorityNodes = new List<LinkedListNode<Document>>(10);
        for (int i = 0; i < 10; i++)
            _priorityNodes.Add(new LinkedListNode<Document>(null));
    }
}
```

Part of the public interface of the class is the method AddDocument. AddDocument does nothing more than call the private method AddDocumentToPriorityNode. The reason for having the implementation inside a different method is that AddDocumentToPriorityNode may be called recursively, as you will see soon:

```
public void AddDocument(Document d)
{
    if (d == null) throw new ArgumentNullException(nameof(d));
    AddDocumentToPriorityNode(d, d.Priority);
}
```

The first action that is done in the implementation of AddDocumentToPriorityNode is a check to see if the priority fits in the allowed priority range. Here, the allowed range is between 0 and 9. If a wrong value is passed, an exception of type ArgumentException is thrown.

Next, you check whether there's already a priority node with the same priority as the priority that was passed. If there's no such priority node in the list collection, AddDocumentToPriorityNode is invoked recursively with the priority value decremented to check for a priority node with the next lower priority.

If there's no priority node with the same priority or any priority with a lower value, the document can be safely added to the end of the linked list by calling the method AddLast. In addition, the linked list is referenced by the priority node that's responsible for the priority of the document.

If there's an existing priority node, you can get the position inside the linked list where the document should be inserted. In the following example, you must determine whether a priority node already exists with the correct priority, or if there's just a priority node that references a document with a lower priority. In the first case, you can insert the new document after the position referenced by the priority node. Because the priority node always must reference the last document with a specific priority, the reference of the priority node must be set. It gets more complex if only a priority node referencing a document with a lower priority exists. Here, the document must be inserted before all documents with the same priority as the priority node. To get the first document of the same priority, a while loop iterates through all linked list nodes, using the Previous property, until a linked list node is reached that has a different priority. This way, you know the position where the document must be inserted, and the priority node can be set:

```
private void AddDocumentToPriorityNode(Document doc, int priority)
{
    if (priority > 9 || priority < 0)
        throw new ArgumentException("Priority must be between 0 and 9");
    if (_priorityNodes[priority].Value == null)
    {
        --priority;
        if (priority < 0)
        {
            // check for the next lower priority
            AddDocumentToPriorityNode(doc, priority);
        }
        else // now no priority nodes exist with the same priority or lower
        {
            // add the new document to the end
            _documentList.AddLast(doc);
            _priorityNodes[doc.Priority] = _documentList.Last;
        }
        return;
    }
    else // a priority node exists
    {
        LinkedListNode<Document> prioNode = _priorityNodes[priority];
        if (priority == doc.Priority)
        {
            // priority node with the same priority exists
            _documentList.AddAfter(prioNode, doc);
        }
        // set the priority node to the last document with the same priority
        _priorityNodes[doc.Priority] = prioNode.Next;
    }
    else // only priority node with a lower priority exists
    {
        // get the first node of the lower priority
        LinkedListNode<Document> firstPrioNode = prioNode;
        while (firstPrioNode.Previous.Value != null &&
            firstPrioNode.Previous.Value.Priority == prioNode.Value.Priority)
        {
            firstPrioNode = firstPrioNode.Previous;
        }
        _documentList.AddBefore(firstPrioNode, doc);
        // set the priority node to the new value
        _priorityNodes[doc.Priority] = firstPrioNode.Previous;
    }
}
```

Now only simple methods are left for discussion. DisplayAllNodes does a foreach loop to display the priority and the title of every document to the console.

The method GetDocument returns the first document (the document with the highest priority) from the linked list and removes it from the list:

```
public void DisplayAllNodes()
{
    foreach (Document doc in _documentList)
    {
        Console.WriteLine($"{doc.Priority}, {doc.Title}");
    }
}

// returns the document with the highest priority
// (that's a first in the linked list)
public Document GetDocument()
{
    Document doc = _documentList.First.Value;
    _documentList.RemoveFirst();
    return doc;
}
```

In the Main method, the PriorityDocumentManager is used to demonstrate its functionality. Eight new documents with different priorities are added to the linked list, and then the complete list is displayed (code file LinkedListSample/Program.cs):

```
public static void Main()
{
    var pdm = new PriorityDocumentManager();
    pdm.AddDocument(new Document("One", "Sample", 8));
    pdm.AddDocument(new Document("Two", "Sample", 3));
    pdm.AddDocument(new Document("Three", "Sample", 4));
    pdm.AddDocument(new Document("Four", "Sample", 4));
    pdm.AddDocument(new Document("Five", "Sample", 1));
    pdm.AddDocument(new Document("Six", "Sample", 9));
    pdm.AddDocument(new Document("Seven", "Sample", 1));
    pdm.AddDocument(new Document("Eight", "Sample", 1));
    pdm.DisplayAllNodes();
}
```

With the processed result, you can see that the documents are sorted first by priority and second by when the document was added:

priority: 9, title six
priority: 8, title one
priority: 8, title four
priority: 4, title three
priority: 3, title two
priority: 1, title five
priority: 1, title seven
priority: 1, title eight

## SORTED LIST

If the collection you need should be sorted based on a key, you can use SortedList<TKey, TValue>. This class sorts the elements based on a key. You can use any type for the value and also for the key. The following example creates a sorted list for which both the key and the value are of type string.

The default constructor creates an empty list, and then two books are added with the Add method. With overloaded constructors, you can define the capacity of the list and pass an object that implements the interface IComparer<TKey>, which is used to sort the elements in the list.

The first parameter of the Add method is the key (the book title); the second parameter is the value (the ISBN). Instead of using the Add method, you can use the indexer to add elements to the list. The indexer requires the key as the index parameter. If a key already exists, the Add method throws an exception of type ArgumentException. If the same key is used with the indexer, the new value replaces the old value (code file SortedListSample/Program.cs):

```
var books = new SortedList<string, string>();
books.Add("Professional WPF Programming", "978-0-470-04180-2");
```
