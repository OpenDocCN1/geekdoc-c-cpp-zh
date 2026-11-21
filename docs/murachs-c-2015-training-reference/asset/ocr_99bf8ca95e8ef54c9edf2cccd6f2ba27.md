# A statement that creates a list of string elements

```
List<string> titles = new List<string>();
```

# A statement that creates a list of decimal elements

```
List<decimal> prices = new List<decimal>();
```

# A statement that creates a list of strings with a capacity of 3

```
List<string> lastNames = new List<string>(3);
```

# Common properties and methods of the List<> class

| Indexer | Description |
|---|---|
| [index] | Gets or sets the element at the specified index.
The index for the first item in a list is 0. |
| Property | Description |
| Capacity | Gets or sets the number of elements a list can hold. |
| Count | Gets the number of elements in a list. |
| Method | Description |
| Add(object) | Adds an element to the end of a list and returns
the element’s index. |
| Clear() | Removes all elements from a list and sets its
Count property to zero. |
| Contains(object) | Returns a Boolean value that indicates if a list
contains the specified object. |
| Insert(index, object) | Inserts an element into a list at the specified index. |
| Remove(object) | Removes the first occurrence of the specified object
from a list. |
| RemoveAt(index) | Removes the element at the specified index of a list. |
| BinarySearch(object) | Searches a list for a specified object and returns the
index for that object. |
| Sort() | Sorts the elements in a list into ascending order. |

# Code that causes the size of a list of names to be increased

```
List<string> lastNames = new List<string>(3);
lastNames.Add("Boehm");
lastNames.Add("Martinez");
lastNames.Add("Murach");
lastNames.Add("Taylor");		//Capacity is doubled to 6 elements
lastNames.Add("Spera");
lastNames.Add("Steelman");
lastNames.Add("Slivkoff");		//Capacity is doubled to 12 elements
```

# Description

+   • A list is a collection that automatically adjusts its capacity to accommodate new elements.
+   • The default capacity of a list is 0 elements, but you can specify a different capacity
+   when you create a list. When the number of elements in a list exceeds its capacity,
+   the capacity is automatically doubled.
+   • The List<> class is in the System.Collections.Generic namespace.