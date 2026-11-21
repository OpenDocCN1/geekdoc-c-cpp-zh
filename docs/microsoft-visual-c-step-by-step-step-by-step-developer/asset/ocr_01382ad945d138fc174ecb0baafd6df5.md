# # The List<T> collection class

The generic `List<T>` class is the simplest of the collection classes. You can use it much like you use an array. You can reference an existing element in a `List<T>` collection by using ordinary array notation, with square brackets and the index of the element, although you can't use array notation to add new elements. However, in general, the `List<T>` class provides more flexibility than arrays do and is designed to overcome the following restrictions exhibited by arrays:

+   - If you want to resize an array, you must create a new array, copy the elements (leaving out some if the new array is smaller), and then update any references to the original array so that they refer to the new array.

+   - If you want to remove an element from an array, you must move all the trailing elements up by one place. Even this doesn't quite work because you end up with two copies of the last element.

+   - If you want to insert an element into an array, you must move elements down by one place to make a free slot. However, you lose the last element of the array!

The following features of the `List<T>` collection class address these limitations:

+   - You don't need to specify the capacity of a `List<T>` collection when you create it; it can grow and shrink as you add elements. There's an overhead associated with this dynamic behavior, and if necessary, you can specify an initial size. However, if you exceed this size, the `List<T>` collection simply grows as necessary.

+   - You can remove a specified element from a `List<T>` collection by using the Remove method. The `List<T>` collection automatically reorders its elements and closes the gap. You can also remove an item at a specified position in a `List<T>` collection by using the RemoveAt method.

+   - You can add an element to the end of a `List<T>` collection by using its Add method. You supply the element to be added. The `List<T>` collection resizes itself automatically.

+   - You can insert an element into the middle of a `List<T>` collection by using the Insert method. Again, the `List<T>` collection resizes itself.

+   - You can easily sort the data in a `List<T>` object by calling the Sort method.

> > **Note** As with arrays, if you use foreach to iterate through a `List<T>` collection, you cannot use the iteration variable to modify the contents of the collection. Additionally, you cannot call the Remove, Add, or Insert method in a foreach loop that iterates through a `List<T>` collection; any attempt to do so results in an `InvalidOperationException` exception.

Here's an example that shows you how you can create, manipulate, and iterate through the contents of a `List<int>` collection:

```
using System;
using System.Collections.Generic;
...
List<int> numbers = new List<int>();
```