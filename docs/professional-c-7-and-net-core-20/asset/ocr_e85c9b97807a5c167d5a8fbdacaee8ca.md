# Code Bloat

You might be wondering how much code is created with generics when instantiating them with different specific types. Because a generic class definition goes into the assembly, instantiating generic classes with specific types doesn't duplicate these classes in the IL code. However, when the generic classes are compiled by the JIT compiler to native code, a new class for every specific value type is created. Reference types share all the implementation code of the same native class. This is because with reference types, only a 4-byte memory address (with 32-bit operating systems) is used as a reference to a reference type. Value types are contained within the memory of the generic instantiated class, and hence every value type can have different memory requirements, a new class for every value type is instantiated.

# Naming Guidelines

If generics are used in the program, it helps when generic types can be distinguished from non-generic types. Here are naming guidelines for generic types:

+   Prefix generic type names with the letter T.

+   If the generic type can be replaced by any class because there's no special requirement, and only one generic type is used, the character T is good as a generic type name:

```
public class List<T> {
    public class LinkedList<T> { }
}
```

+   If there's a special requirement for a generic type (for example, it must implement an interface or derive from a base class), or if two or more generic types are used, use descriptive names for the type names:

```
public delegate void EventHandler<TEventArgs>(object sender,
    TEventArgs e);
public delegate TOutput Converter<TInput, TOutput>(TInput from);
public class SortedList<Key, TValue> { }
```

# CREATING GENERIC CLASSES

The example in this section starts with a normal, non-generic simplified linked list class that can contain objects of any kind, and then converts this class to a generic class.

With a linked list, one element references the next one. Therefore, you must create a class that wraps the object inside the linked list and references the next object. The class LinkedListNode contains a property named Value that is initialized with the constructor. In addition to that, the LinkedListNode class contains references to the next and previous elements in the list that can be accessed from properties (code file LinkedListObjects/LinkedListNode.cs):

```
public class LinkedListNode
{
    public LinkedListNode(object value) => Value = value;

    public object Value { get; }
    public LinkedListNode Next { get; internal set; }
    public LinkedListNode Prev { get; internal set; }
}
```

The LinkedList class includes First and Last properties of type LinkedListNode that mark the beginning and end of the list. The method AddLast adds a new element to the end of the list. First, an object of type LinkedListNode is created. If the list is empty, then the First and Last properties are set to the new element; otherwise, the new element is added as the last element to the list. By implementing the GetEnumerator method, it is possible to iterate through the list with the foreach statement.

The GetEnumerator method makes use of the yield statement for creating an enumerator type:

```
public class linkedList: IEnumerable
{
    public LinkedListNode First { get; private set; }
}
```