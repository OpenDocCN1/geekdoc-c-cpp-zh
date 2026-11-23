```
{
    Console.WriteLine($"{doc.Priority}, {doc.Title}");
}
```

```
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
    pdm.DisplayAllModes();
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

# SORTED LIST

If the collection you need should be sorted based on a key, you can use SortedList<TKey, TValue>. This class sorts the elements based on a key. You can use any type for the value and also for the key. The following example creates a sorted list for which both the key and the value are of type string.

The default constructor creates an empty list, and then two books are added with the Add method. With overloaded constructors, you can define the capacity of the list and pass an object that implements the interface IComparer<TKey>, which is used to sort the elements in the list.

The first parameter of the Add method is the key (the book title); the second parameter is the value (the ISBN). Instead of using the Add method, you can use the indexer to add elements to the list. The indexer requires the key as the index parameter. If a key already exists, the Add method throws an exception of type ArgumentException. If the same key is used with the indexer, the new value replaces the old value (code file SortedListSample/Program.cs):

```
var books = new SortedList<string, string>();
books.Add("Professional WPF Programming", "978-0-470-04180-2");
```