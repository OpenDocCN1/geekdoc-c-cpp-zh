
## What Is the IEnumerable<T> Interface?

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_279_0.png)

### Key Points

The enumerator object that the GetEnumerator method of the IEnumerable<T> interface returns must implement the IEnumerable<T> interface. This interface defines the following members:

- bool MoveNext();
- T Current { get; }
- void Reset();

When you instantiate an enumerator, it does not initially reference any items in the collection. You use the MoveNext method to move to the first item in the collection. This method returns a Boolean value: it returns true if it successfully found an item to reference; otherwise, it returns false. You can then retrieve the item by using the Current property. This property is read-only; you cannot use it to update data. You can then move to the next item by calling the MoveNext method and use the Current property to access this item. You can access the Current property repeatedly without calling the MoveNext method; however, you will obtain multiple references to the same item. The **Reset** method resets the internal state of the enumerator so that a subsequent call to the **MoveNext** method will place the enumerator over the first item in the collection again.

The fact that the **Current** property is read-only has an effect on the control variable in a foreach loop. In the following code example, the datum variable is populated by using the **Current** property. This variable is also read-only, and your code will fail to compile if you attempt to modify it explicitly.

```
foreach (int datum in integerCollectionObject)
{
    ...
    datum = datum / 2; // Compilation error
    ...
}
```

Note that it is also an error to access the **Current** property before you call the **MoveNext** method at least once after you have created the enumerator or called the **Reset** method. In this situation, the enumerator should throw an **InvalidOperationException** exception. Using the **Current** property should also throw an exception if the last call to the **MoveNext** method returns **false**, because this indicates that you have moved past the end of the collection. The **foreach** statement prevents you from doing this accidentally, but you can also access the methods of an enumerator directly, in this case, you should be prepared to catch and handle these exceptions.

An enumerator remains valid as long as the collection remains unchanged. If the collection changes—for example, elements are added, modified, or deleted—the enumerator is irrecoverably invalidated, and the next call to the **MoveNext** or **Reset** methods should throw an **InvalidOperationException** exception. If the collection is modified between calls to the **MoveNext** method and accessing the **Current** property, the **Current** property returns the element that it is set to, even if the enumerator is already invalidated.

Question: How does the **MoveNext** method indicate to the caller that advancing any further would result in an invalid state because the enumerator has reached the end of the collection?

### Additional Reading

For more information about the **IEnumerator<T>** interface, see the **IEnumerator<T>** Interface page at http://go.microsoft.com/fwlink/?LinkId=192974.

## Implementing an Enumerator Manually

- 1. Implement the `IEnumerator<T>` interface
- 2. Define the `Current` property of type `T`
- 3. Define the `MoveNext` method that advances to the next item in the collection
- 4. Define the `Reset` method to move back to before the first item

```
partial class CustomCollectionClass<T> : IEnumerator<T>
{
    int pointer = -1;
    public T Current
    get
    {
        if (pointer == -1) {return pointer;}
        else {throw new InvalidOperationException();}
    }
    public bool MoveNext()
    {
        if (pointer < (vals.Length - 1))
        {
            pointer++;
            return true;
        }
        else {return false;}
    }
    public void Reset() { pointer = -1; }
}
```

### Key Points

When you manually implement the `IEnumerator<T>` interface, you must provide implementations for the `Current` property, the `MoveNext` method, and the `Reset` method.

The following code example shows how you can implement the `IEnumerator<T>` interface manually in a custom collection class. The collection class stores data internally in an array. The `MoveNext` method maintains an index into the array, and the `Current` property returns the item that is located at this index.

```csharp
class CustomCollectionClass<T> : IEnumerator<T>
{
    // An array that stores data internally.
    T[] vals = new T[20];

    ...

    // An int object to hold the current position of the enumerator.
    int pointer = -1;
    #region IEnumerator<T> Members
    // Define a Current property to return the current item.
    // You should include validation to ensure that the pointer is
    // currently valid.
    public T Current
    {
        get
        {
            // Check that the state is valid.
            if (pointer != -1)
                return vals[pointer];
            // Throw an exception if the current state is not valid.
            else
            {
                throw new InvalidOperationException();
            }
        }
    }
    #endregion

    #region IDisposable Members

    // Implement the IDisposable interface and associated methods.
    public void Dispose()
    {
        GC.SuppressFinalize(this);
        finalized = true;
    }
    #endregion

    #region IEnumerable Members

    // Define a Current property for the IEnumerable interface.
    // Return the Current property from the type-safe generic
    // IEnumerator<T> interface.
    object IEnumerator.Current
    {
        get { return (object)Current; }
    }

    // Define a MoveNext method that advances the enumerator to the
    // next item in the collection.
    public bool MoveNext()
    {
        // You should check that the enumerator will not pass the end
        // of the collection if you advance it.
        if (pointer < (vals.Length - 1))
        {
            pointer++;
            // Return true if the enumerator successfully advances.
            return true;
        }
        else
        {
            // Return false if the enumerator will pass the end of the
            // collection if you advance it.
            return false;
        }
    }

    // Define a Reset method that restores the enumerator to the
    // initial state, before the first item.
    public void Reset()
    {
        pointer = -1;
    }
    #endregion
}
```

Question: In the code example on the slide that is associated with this topic, the get accessor checks that the value of the pointer variable is not -1 before it returns a value. -1 is the initial value for the pointer. Why would -1 be the initial value, and why does the Reset method set the pointer back to -1?

## Implementing an Enumerator by Using an Iterator

An iterator returns (or yields) a sequence of ordered data that the compiler can use to build an enumerator

**Use a yield return statement to return each item from the collection in order**

```csharp
// Assume data is a valid object.
public IEnumerable<T> Backwards
{
    get
    {
        for (int i = data.Count - 1; i >= 0; i--)
            yield return data[i];
    }
}
```

- The compiler uses the items that an iterator returns to define a type that implements both the `IEnumerator<T>` and `IEnumerable<T>` interfaces, which include the `Current` property and the `MoveNext`, `Reset`, and `GetEnumerator` methods
- If you use an iterator in a property, you should return an instance of the `IEnumerable<T>` interface that you can use with `foreach` statements

### Key Points

As an alternative to implementing an enumerator manually, you can implement an enumerator by using an iterator. An iterator is a block of code that yields an ordered sequence of values. In addition, an iterator is not a member of an enumerable class; instead, it specifies the sequence that an enumerator should use to return its values. In other words, an iterator is just a description of the enumeration sequence that the C# compiler can use to create its own enumerator.

The `BasicCollection<T>` class in the following code example illustrates how to implement an iterator. The class uses a `List<T>` object to hold data and provides the `FillList` method to populate this list. Also note that the `BasicCollection<T>` class implements the `IEnumerable<T>` interface. The `GetEnumerator` method is implemented by using an iterator.

```csharp
using System;
using System.Collections.Generic;
using System.Collections;

class BasicCollection<T> : IEnumerable<T>
{
```
