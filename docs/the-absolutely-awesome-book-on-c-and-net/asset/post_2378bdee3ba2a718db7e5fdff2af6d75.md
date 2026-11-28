
```csharp
object IEnumerator.Current => Current;
public bool MoveNext()
{
    index++;
    return index < array.Length;
}
```

In this implementation, the Current property returns the default value for the type when the enumerator is positioned before the first item or after the last item. This is not required by the interface specification as the value is not defined in such cases and the Current property should not even be accessed from consuming code.

There are two more methods that need to be implemented:

```csharp
public void Reset()
{
    index = -1;
}
public void Dispose()
{ }
```

The Reset method resets the position back to the beginning. However, it's not required to be implemented and should not be relied upon in the consuming code. The method could simply throw a NotSupportedException when invoked.

The Dispose method is empty in my case because the class isn't handling any unmanaged resources. Otherwise I would need to do all the cleanup inside it (e.g. close connection to a database). You can read more about implementing the Dispose method correctly in Chapter 30: "What's special about the IDisposable interface?".

With all this code in place, a method returning an IEnumerable can now simply create a new instance of the ArrayWrapper<T> class:

```csharp
public static IEnumerable<T> GetArrayWrapper<T>(T[] array) => new ArrayWrapper<T>(array);
```

Fortunately, you usually won't need to implement the IEnumerable and IEnumerator interfaces to return an IEnumerable. You can avoid writing all of that code by taking advantage of support for iterators in C#. By using the yield return keywords, equivalent functionality can be achieved with much lesser code:

```csharp
public static IEnumerable<T> GetArrayWrapperWithYield<T>(T[] array)
{
    if (array == null)
    {
        throw new ArgumentNullException(nameof(array));
    }
    for (var index = 0; index < array.Length; index++)
    {
        yield return array[index];
    }
}
```

Apart from the null check, the method consists only of a simple loop, iterating over the items in the array and returning each one using the yield return statement. Every time this line is reached, the execution of the method will stop until the MoveNext() method of the IEnumerable instance in use is called again. The compiler will automatically generate the code required to achieve such functionality. The generated code will actually be very similar to the hand coded implementation of the IEnumerable interface we just saw.

The yield return syntax is not only useful for iterating over collections stored in memory. It could just as well be used for retrieving data from external data sources involving I/O operations, e.g files or databases.

The values returned could also be calculated on-the-fly as in the following example:

```csharp
public static IEnumerable<long> GetFibonacciSequence()
{
    yield return 1;
    yield return 1;
    long preprevious = 1;
    long previous = 1;
    while (true)
    {
        var current = preprevious + previous;
        preprevious = previous;
        previous = current;
        yield return current;
    }
}
```

The IEnumerable returned by this method will return the Fibonacci sequence of numbers, when iterated over (i.e. each number will be the sum of the previous two numbers). Since all the values are not stored in memory, but calculated as needed, the numbers could in theory be iterated over forever (if we ignore the problem of numeric overflow when the calculated value goes over the maximum value supported by the long data type).

While such an implementation might seem like a good idea, it can cause problems for consuming code which is not aware of the implementation details. When the IEnumerable returned by this method is used in a simple foreach loop, it will never exit. The same will happen if the ToArray or ToList LINQ method is called on it. It would be much safer if the GetFibonacciSequence method accepted a parameter with the stopping criteria for the loop, e.g. a maximum number of items or a maximum value returned.

## Q45. What advantages do Collection classes have over Arrays?

Arrays are represented in memory as a contiguous block of memory with individual values in it stored in subsequent memory locations.

![](img/b98a38c540857907ae1e7d5272514e49_244_0.png)

Figure 1: Memory representation of an array

This allows efficient access to individual values since the memory location of each value in the array can easily be calculated from the index:

```csharp
var array = new[] { 1, 2, 3, 4, 5 };
var item = array[2];
```

The time complexity of the operation is O(1). Changing a value at a specific index is just as efficient:

```csharp
array[2] = 0;
```

On the other hand, inserting an additional value into the array can't be implemented efficiently and has the time complexity O(n):

```csharp
public static T[] InsertIntoArray<T>(T[] array, int index, T item)
{
    var newArray = new T[array.Length + 1];
    for (int i = 0; i < index; i++)
    {
        newArray[i] = array[i];
    }
    newArray[index] = item;
    for (int i = index + 1; i < newArray.Length; i++)
    {
        newArray[i] = array[i - 1];
    }
    return newArray;
}
```

```csharp
var newArray = InsertIntoArray(array, 2, 0);
```

Because all of the allocated memory is already filled with values, a new larger block of memory needs to be allocated. Existing values must be copied to it and the new value must be inserted in the correct location. Since a new array has to be created, any code that previously used the array still has a reference pointing to the original array without the new value, and must update it to point to the new array with all the items.

![](img/b98a38c540857907ae1e7d5272514e49_245_0.png)

Figure 2: Inserting a value into an array

Although the List<T> collection also has its values stored in a contiguous block of memory, it resolves at least some of these inconveniences:

It hides the actual memory representation from the consumer. Even if a new block of memory needs to be allocated, it can still be accessed through the unchanged reference to the same instance of List<T>.

The class implements methods for additional common operations (such as adding and removing values) which can be used without having to know the internal details of how the values are stored in memory:

```csharp
var list = new List<int> { 1, 2, 3, 4, 5 };
list.Insert(2, 0);
```

To avoid new memory allocations whenever an item is inserted into the list, a larger buffer of memory is allocated in advance. As long as some of it is still unused, the insert operation can avoid copying all values and only move the values positioned after the inserted value to make place for it:

![](img/b98a38c540857907ae1e7d5272514e49_246_0.png)

Figure 3: Inserting a value into a list

The time complexity of the Insert operation is still O(n), but at least no memory operations mean less work for the garbage collector.

Adding an item to the end of the list will have the time complexity O(1) in most cases:

```csharp
list.Add(6);
```

![](img/b98a38c540857907ae1e7d5272514e49_246_1.png)

Figure 4: Adding an item to the end of the list

Only when all the allocated memory is already in use, the Add operation will have the complexity O(n) because all items will have to be copied to the new memory buffer:

![](img/b98a38c540857907ae1e7d5272514e49_247_0.png)

Figure 5: Adding an item to the end of the list when the buffer is full

The memory buffer will double in size whenever this happens. When we can anticipate the required capacity in advance, we can specify it when creating the instance of List<T> and avoid memory reallocations altogether:

```csharp
var list = new List<int>(25);
```

There are other types of collections available in the Base Class Library. If we don't need to access the items by index but would like to insert items more efficiently, we can use LinkedList<T> instead of List<T>:

```csharp
var linkedList = new LinkedList<int>(new[] { 1, 2, 3, 4, 5 });
var secondNode = linkedList.First.Next;
linkedList.AddAfter(secondNode, 0);
```

As the name implies, the values are stored in a doubly linked list:

![](img/b98a38c540857907ae1e7d5272514e49_247_1.png)

Figure 6: Memory representation of a linked list

To insert a new value anywhere in the list, only the references from its two neighboring nodes need to be updated. This results in the time complexity O(1):
