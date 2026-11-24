
## The Stack Collection Class

The Stack class is a FILO data structure. The Stack class exposes Push and Pop methods to add and remove items. When you use the Push method to add an object to a Stack collection, the object is added to the start of the collection; when you use the Pop method on an object, it is automatically removed from the start of the collection and returned. Like the Queue class, the Stack class provides the Peek method to return the item at the start of the Stack collection without removing it.

The Stack class grows automatically as objects are added to the collection. If you need to recover memory from the Stack object, by reducing the size of the collection, you can use the TrimToSize method.

The following code example shows a simple use of the Stack class.

```
// Create a new Stack object.
Stack stack = new Stack();

// Add values to the Stack collection.
stack.Push("Value 1");
stack.Push("Value 2");
stack.Push("Value 3");
stack.Push("Value 4");

// Retrieve a value from the Stack collection without
// removing it from the Stack collection.
string peekValueFromCollection = (string)stack.Peek();
// Returns "Value 4"

// Retrieve an object from the Stack collection.
string valueFromCollection = (string)stack.Pop();
// Returns "Value 4"

// Retrieve another object from the Stack collection.
string valueFromCollection2 = (string)stack.Pop();
// Returns "Value 3"
```

## The Hashtable Collection Class

The Hashtable class enables you to store key and value pairs in a rapid access collection. When you add an item to a Hashtable class by using the Add method, you must provide both a key and a value. The key must be unique in the collection, but the value can be a duplicate. The Hashtable class stores objects based on the hash value of the key.

You retrieve a value from a Hashtable class by using an indexer and specifying the key of the value that you want to retrieve. The Hashtable class hashes the key to identify the location of the required value. The **Hashtable** class is significantly faster than other collections for retrieving an item from a large collection because it searches fewer items to locate the correct value. However, for smaller collections, the overhead of generating a hash every time you add a value to the collection can actually reduce the performance of your application. Therefore, for smaller collections, you should consider using another collection class.

The **Hashtable** class relies on creating hashes of values that are added to the collection; for this reason, you can only add keys to the collection where the type of the key implements the **GetHashCode** method. Every object includes a default implementation of the **GetHashCode** method, which is inherited from the **System.Object** class. However, you may often need to add a more complex hashing algorithm to any types that you develop. When you develop a hashing algorithm for use with a **Hashtable** collection class, you should use a case-insensitive algorithm.

The following code example shows a simple use of the **Hashtable** class.

```csharp
// Create a new Hashtable object.
Hashtable hashtable = new Hashtable();

// Add values to the Hashtable collection.
hashtable.Add("Key A", "Value");
hashtable.Add("Key B", "Value 2");
hashtable.Add("Key C", "Value 3");
hashtable.Add("Key D", "Value 4");

// Remove an item from the Hashtable collection by specifying the key.
hashtable.Remove("Key C");

// Retrieve an item from the Hashtable collection
// by specifying the key.
string valueFromCollection = (string)hashtable["Key B"];
// Returns "Value 2"
```

## The SortedList Collection Class

Like a **Hashtable** class, the **SortedList** collection class stores a collection of key/value object pairs. However, values in the collection are sorted by using the key. If you iterate through the data in a **SortedList** collection, the data will be presented in key order.

The following code example shows a simple use of the **SortedList** class.

```
// Create a new SortedList object.
SortedList sortedlist = new SortedList();

// Add values to the SortedList collection.
sortedlist.Add("Key A", "Value");
sortedlist.Add("Key B", "Value 2");
sortedlist.Add("Key C", "Value 3");
sortedlist.Add("Key D", "Value 4");

// Remove an item from the SortedList by specifying the key.
sortedlist.Remove("Key C");

// Retrieve an item from the SortedList collection
// by specifying the key.
string valueFromCollection = (string)sortedlist["Key B"];
// Returns "Value 2".

// Retrieve an item from the SortedList collection
// by specifying the index.
string valueFromCollection2 = (string)sortedlist.GetByIndex(0);
// Returns "Value".
```

Question: When would you use a Hashtable collection?

## Additional Reading

For more information about the common collection types, see the Commonly Used Collection Types page at http://go.microsoft.com/fwlink/?LinkId=192963.

## Using Collection Initializers

You can use the **Add** method to add items to a collection

```
ArrayList al1 = new ArrayList();
al1.Add("Value");
al1.Add("Another Value");
```

You can also use a collection initializer to add items to a collection when you define the collection

```
// Assume person1 and person2 are instantiated
// Person objects.
ArrayList al2 = new ArrayList()
{
    person1,
    person2
};
```

You can combine collection initializers with object initializers

```
ArrayList al3 = new ArrayList()
{
    new Person() {Name="James", Age=45},
    new Person() {Name="Tom", Age=31}
};
```

## Key Points

When you create an instance of a collection class, you typically use the **Add** method to add items to the collection. If you need to add items to the collection as soon as you have created it, you may often end up with code that resembles the following code example.

```
ArrayList al = new ArrayList();
al.Add("Value");
al.Add("Another Value");
```

An alternative to writing several statements is to use a collection initializer. A collection initializer has a similar syntax to an object initializer; you define the collection type and then you add values to the collection in braces, separated by commas, before the semicolon. The following code example shows how you can use a collection initializer instead of using the **Add** method.

```
ArrayList al = new ArrayList() {"Value", "Another Value"};
```

You can combine collection initializers with object initializers to add new objects to a collection. The following code example shows how you can combine object initializers with collection initializers.

```
ArrayList al2 = new ArrayList()
{
    new Person() {Name="James", Age=45},
    new Person() {Name="Tom", Age=31}
};
```

Note: You can also use collection initializers with collection classes that expose an Add method. The compiler uses the Add method to add objects that are specified in the collection initializer to the collection. Collection classes such as the Queue class, which does not expose an Add method, do not support collection initializers.

Question: Can you use a collection initializer with the Stack collection class?

## Additional Reading

For more information about collection initializers, see the Object and Collection Initializers (C# Programming Guide) page at http://go.microsoft.com/fwlink/?LinkId=192964.

## Demonstration: Using Collections

In this demonstration, you will see how to:

- Use a **SortedList** class to store a collection of **Person** objects by using the name property as the key
- Access a **Person** object by using the name of the **Person** class to retrieve the object from the collection.
- Add a **Person** object to a **Queue** collection class by using a collection initializer
- Retrieve an object from a **Queue** collection

## Key Points

In this demonstration, you will see how to:

- Use a **SortedList** class to store a collection of **Person** objects by using the name property as the key.
- Access a **Person** object by using the name of the **Person** class to retrieve the object from the collection.
- Add a **Person** object to a **Queue** collection class by using a collection initializer.
- Retrieve an object from a **Queue** collection.

## Demonstration Steps

- 1. Log on to the 10266A-GEN-DEV virtual machine as **Student** with the password **Pa$$word**.
- 2. Start Microsoft Visual Studio® 2010.
