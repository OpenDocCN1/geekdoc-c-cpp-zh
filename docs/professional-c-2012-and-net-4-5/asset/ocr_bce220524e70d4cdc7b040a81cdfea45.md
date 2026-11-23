> NOTE The GetEnumerator() method is defined with the interface IEnumerable. The foreach statement doesn't really need this interface implemented in the collection class. It's enough to have a method with the name GetEnumerator() that returns an object implementing the IEnumerable interface.

# IEnumerator Interface

The foreach statement uses the methods and properties of the IEnumerator interface to iterate all elements in a collection. For this, IEnumerator defines the property Current to return the element where the cursor is positioned, and the method MoveNext() to move to the next element of the collection. MoveNext() returns true if there's an element, and false if no more elements are available.

The generic version of this interface IEnumerable<T> derives from the interface IDisposable and thus defines a Dispose() method to clean up resources allocated by the enumerator.

> NOTE The IEnumerator interface also defines the Reset() method for COM interoperability. Many .NET enumerators implement this by throwing an exception of type NotSupportedException.

# foreach Statement

The C# foreach statement is not resolved to a foreach statement in the IL code. Instead, the C# compiler converts the foreach statement to methods and properties of the IEnumerator interface. Here's a simple foreach statement to iterate all elements in the persons array and display them person by person:

```
foreach (var p in persons)
{
    Console.WriteLine(p);
}
```

The foreach statement is resolved to the following code segment. First, the GetEnumerator() method is invoked to get an enumerator for the array. Inside a while loop, as long as MoveNext() returns true, the elements of the array are accessed using the Current property:

```
IEnumerator<Person> enumerator = persons.GetEnumerator();
while (enumerator.MoveNext())
{
    Person p = enumerator.Current;
    Console.WriteLine(p);
}
```

# yield Statement

Since the first release of C#, it has been easy to iterate through collections by using the foreach statement. With C# 1.0, it was still a lot of work to create an enumerator. C# 2.0 added the yield statement for creating enumerators easily. The yield return statement returns one element of a collection and moves the position to the next elements, and yield break stops the iteration.

The next example shows the implementation of a simple collection using the yield return statement. The class HelloCollection contains the method GetEnumerator(). The implementation of the