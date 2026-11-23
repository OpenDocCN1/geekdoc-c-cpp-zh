
```csharp
{ // check for the next lower priority
    AddDocumentToPriorityNode(doc, priority);
}
else // now no priority node exists with the same priority or lower
{ // add the new document to the end
    documentList.AddLast(doc);
    priorityNodes[doc.Priority] = documentList.Last;
    return;
}
else // a priority node exists
{
    LinkedListNode<Document> prioNode = priorityNodes[priority];
    if (priority == doc.Priority)
    { // priority node with the same priority exists
        documentList.AddAfter(prioNode, doc);
        // set the priority node to the last document with the same priority
        priorityNodes[doc.Priority] = prioNode.Next;
    }
    else // only priority node with a lower priority exists
    { // get the first node of the lower priority
        LinkedListNode<Document> firstPrioNode = prioNode;
        while (firstPrioNode.Previous != null &&
            firstPrioNode.Previous.Value.Priority == prioNode.Value.Priority)
        {
            firstPrioNode = prioNode.Previous;
            prioNode = firstPrioNode.Previous;
        }
        documentList.AddBefore(firstPrioNode, doc);
        // set the priority node to the new value
        priorityNodes[doc.Priority] = firstPrioNode.Previous;
    }
}
}
```

Now only simple methods are left for discussion. DisplayAllNodes() just does a foreach loop to display the priority and the title of every document to the console.

The method GetDocument() returns the first document (the document with the highest priority) from the linked list and removes it from the list:

```csharp
public void DisplayAllNodes()
{
    foreach (Document doc in documentList)
        Console.WriteLine("priority: {0}, title {1}", doc.Priority, doc.Title);
}
```

```csharp
// returns the document with the highest priority
// that's first in the linked list
public Document GetDocument()
{
    Document doc = documentList.First.Value;
    documentList.RemoveFirst();
    return doc;
}
```

In the Main() method, the PriorityDocumentManager is used to demonstrate its functionality. Eight new documents with different priorities are added to the linked list, and then the complete list is displayed:

```csharp
static void Main()
{
    PriorityDocumentManager pdm = new PriorityDocumentManager();
    pdm.AddDocument(new Document("one", "Sample", 8));
    pdm.AddDocument(new Document("two", "Sample", 3));
    pdm.AddDocument(new Document("three", "Sample", 4));
    pdm.AddDocument(new Document("four", "Sample", 8));
    pdm.AddDocument(new Document("five", "Sample", 1));
    pdm.AddDocument(new Document("six", "Sample", 9));
    pdm.AddDocument(new Document("seven", "Sample", 1));
    pdm.AddDocument(new Document("eight", "Sample", 1));
    pdm.DisplayAllNodes();
}
```

code snippet LinkedListSample/Program.cs

With the processed result, you can see that the documents are sorted first by the priority and second by when the document was added:

- priority: 9, title six
- priority: 8, title one
- priority: 8, title four
- priority: 4, title three
- priority: 3, title two
- priority: 1, title five
- priority: 1, title seven
- priority: 1, title eight

## SORTED LIST

If the collection you need should be sorted based on a key, you can use SortedList<TKey, TValue>. This class sorts the elements based on a key. Not only can you use any type for the value, but also for the key.

The example creates a sorted list where both the key and the value are of type string. The default constructor creates an empty list, and then two books are added with the Add() method. With overloaded constructors, you can define the capacity of the list and also pass an object that implements the interface IComparer<TKey>, which is used to sort the elements in the list.

The first parameter of the Add() method is the key (the book title); the second parameter is the value (the ISBN number). Instead of using the Add() method, you can use the indexer to add elements to the list. The indexer requires the key as index parameter. If a key already exists, the Add() method throws an exception of type ArgumentException. If the same key is used with the indexer, the new value replaces the old value.

> SortedList<TKey, TValue> allows only one value per key. If you need multiple values per key you can use Lookup<TKey, TElement>.

```csharp
var books = new SortedList<string, string>();
books.Add("C# 2008 Wrox Box", "978-0-470-407205-7");
books.Add("Professional ASP.NET MVC 1.0", "978-0-470-38461-9");
books["Beginning Visual C# 2008"] = "978-0-470-19135-4";
books["Professional C# 2008"] = "978-0-470-19137-6";
```

code snippet SortedListSample/Program.cs

You can iterate through the list by using a foreach statement. Elements that are returned by the enumerator are of type KeyValuePair<TKey, TValue>, which contains both the key and the value. The key can be accessed with the Key property, and the value can be accessed with the Value property:

```csharp
foreach (KeyValuePair<string, string> book in books)
{
    Console.WriteLine("{0}, {1}", book.Key, book.Value);
}
```

The iteration displays book titles and ISBN numbers ordered by the key:

```
Beginning Visual C# 2008, 978-0-470-19135-4
C# 2008 Wrox Box, 978-0-470-407205-7
Professional ASP.NET MVC 1.0, 978-0-470-38461-9
Professional C# 2008, 978-0-470-19137-6
```

You can also access the values and keys by using the Values and Keys properties. The Values property returns IList<TValue> and the Keys property returns IList<TKey>, so you can use these properties with a foreach:

```csharp
foreach (string isbn in books.Values)
{
    Console.WriteLine(isbn);
}

foreach (string title in books.Keys)
{
    Console.WriteLine(title);
}
```

The first loop displays the values, and next the keys:

```
978-0-470-19135-4
978-0-470-407205-7
978-0-470-38461-9
978-0-470-19137-6
Beginning Visual C# 2008
C# 2008 Wrox Box
Professional ASP.NET MVC 1.0
Professional C# 2008
```

If you try to access an element with an indexer passing a key that does not exist, an exception of type KeyNotFoundException is thrown. To avoid that exception you can use the method ContainsKey() that returns true if the key passed exists in the collection, or you can invoke the method TryGetValue() that tries to get the value but doesn't throw an exception if the value is not here:

```csharp
string isbn;
string title = "Professional C# 7.0";
if (!books.TryGetValue(title, out isbn))
{
    Console.WriteLine("{0} not found", title);
}
```

## DICTIONARIES

Dictionaries represent a sophisticated data structure that allows you to access an element based on a key. Dictionaries are also known as hash tables or maps. The main feature of dictionaries is fast lookup based on keys. You can also add and remove items freely, a bit like a `List<T>`, but without the performance overhead of having to shift subsequent items in memory.

Figure 10-5 shows a simplified representation of a dictionary. Here `employee-ids` such as B4711 are the keys added to the dictionary. The key is transformed into a hash. With the hash a number is created to associate an index with the values. The index then contains a link to the value. The figure is simplified because it is possible that a single index entry can be associated with multiple values, and the index can be stored as a tree.

![](img/70ec1e507fa16a933b9a183760a019c9_309_0.png)

**FIGURE 10-5**

The .NET Framework offers several dictionary classes. The main class you can use is `Dictionary<TKey, TValue>`.

### Key Type

A type that is used as a key in the dictionary must override the method `GetHashCode()` of the `Object` class. Whenever a dictionary class needs to work out where an item should be located, it calls the `GetHashCode()` method. The `int` that is returned by `GetHashCode()` is used by the dictionary to calculate an index of where to place the element. We don’t go into this part of the algorithm. What you should know is that it involves prime numbers, so the capacity of a dictionary is a prime number.

The implementation of `GetHashCode()` must satisfy these requirements:

- The same object should always return the same value.
- Different objects can return the same value.
- It should execute as quickly as possible; it must be inexpensive to compute.
- It must not throw exceptions.
- It should use at least one instance field.
