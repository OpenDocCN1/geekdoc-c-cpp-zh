
## Q16. How can multi-dimensional data be modelled using arrays?

In their simplest form, arrays are a single-dimensional ordered collection of values of the same type which can be accessed by their zero-based indexes. Their size is set when they are created; either uninitialized, or with an initial collection of values:

```
var uninitializedArray = new int[10];
var initializedArray = new[] { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
var valueFromArray = initializedArray[0];
```

Arrays are always allocated as a contiguous block of memory for all the values in the array. For value types, the values are stored directly in the array. For reference types, the array contains only references to the objects allocated on the heap.

![](img/b98a38c540857907ae1e7d5272514e49_93_0.png)

Figure 1: An array of value types vs. an array of reference types

Their size can be inspected at runtime using the Length property. To change their size, Array.Resize can be used. Use it with caution when dealing with large arrays, because it needs to allocate a completely new array of the requested size, and then copy across all the values from the old array.

```
Array.Resize(ref initializedArray, initializedArray.Length + 1);
```

To model multi-dimensional data with arrays, two different approaches can be used. The obvious one relies on multi-dimensional arrays. They are like single-dimensional arrays, except that their size is specified for more than one dimension.

```
var uninitialized2dArray = new int[5, 5];
var initialized2dArray = new[,]
{
    { 0, 1, 2, 3, 4 },
    { 1, 2, 3, 4, 5 },
    { 2, 3, 4, 5, 6 },
    { 3, 4, 5, 6, 7 },
    { 4, 5, 6, 7, 8 }
};
var valueFrom2dArray = initialized2dArray[0, 0];
```

We can imagine that in a two-dimensional array, the values are organized in a table instead of in a single row or list.

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|

| 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 2 | 3 | 4 | 5 |
| 2 | 3 | 4 | 5 | 6 |
| 3 | 4 | 5 | 6 | 7 |
| 4 | 5 | 6 | 7 | 8 |

Figure 2: A single-dimensional array and a two-dimensional array

A multi-dimensional array still needs to be allocated as a contiguous block of memory. Based on index values, the offset from the starting memory location can be calculated for each value.

The value returned by the Length property of a multi-dimensional array might seem a bit surprising – it returns the total number of elements in the array across all dimensions. To get the size for individual dimensions, the Rank property and the GetLength method must be used instead:

```
var totallength = initialized2dArray.Length; // = 25
var dimensionsCount = initialized2dArray.Rank; // = 2
var firstDimensionLength = initialized2dArray.GetLength(0); // = 5
var secondDimensionLength = initialized2dArray.GetLength(1); // = 5
```

There's no built-in Array.Resize method equivalent for multi-dimensional arrays. You could implement it yourself by creating a new multi-dimensional array with the desired size and then correctly copying the values across for each dimension. However, the end result will be even more inefficient than in the case of a single-dimensional array.

The alternative approach to modelling multi-dimensional data uses arrays of arrays, also called jagged arrays. In the two-dimensional case, the first dimension would be a regular single-dimensional array containing single-dimensional arrays of values, instead of the values directly:

```
var uninitializedJaggedArray = new[]
{
    new int[5],
    new int[5],
    new int[5],
    new int[5],
    new int[5]
};
```

```
var initializedJaggedArray = new int[][]
{
    new[] { 0, 1, 2, 3, 4 },
    new[] { 1, 2, 3, 4, 5 },
    new[] { 2, 3, 4, 5, 6 },
    new[] { 3, 4, 5, 6, 7 },
    new[] { 4, 5, 6, 7, 8 }
};
```

```
var valueFromJaggedArray = initializedJaggedArray[0][0];
```

Because of different structuring of data, the syntax for accessing individual values is also different. Instead of listing all the indexes in a single pair of brackets, each index needs to be inside its own brackets.

In a two-dimensional jagged array, the first index selects the inner array and the second index selects a value inside that array.

The memory for jagged arrays is not allocated contiguously any more. Each array (the root array for the first dimension and each of the child ones for the second dimension) is allocated independently of the others in a separate block of memory:

![](img/b98a38c540857907ae1e7d5272514e49_95_0.png)

Figure 3: Memory allocation for a jagged array

This also allows individual inner arrays to be of different lengths. That's where the name jagged comes from.

```csharp
var jaggedArray = new int[][]
{
    new[] { 0 },
    new[] { 1, 2 },
    new[] { 1, 2, 3 },
    new[] { 1, 2, 3, 4 },
    new[] { 1, 2, 3, 4, 5 }
};
```

While such a jagged data structure can be useful and more effective in certain scenarios, it requires additional caution when accessing individual values. The irregular structure of data increases the risk of attempting to access a non-existent value with an out-of-range index.

```csharp
var nonExistentValue = jaggedArray[0][2]; // throws IndexOutOfRangeException
```

Since a jagged array is not a single data structure, but a combination of multiple ones, the Length and Rank properties behave accordingly.

```csharp
var rootRank = jaggedArray.Rank; // = 1
var rootLength = jaggedArray.Length; // = 5
var inner0Rank = jaggedArray[0].Rank; // = 1
var inner0Length = jaggedArray[0].Length; // = 1
var inner1Rank = jaggedArray[1].Rank; // = 1
var inner1Length = jaggedArray[1].Length; // = 2
```

The Resize method works as expected for each individual array as well.

## Q17. What are some of the less commonly used C# operators?

There's a large collection of operators available in C#. Many are common to most programming languages and we use them regularly, e.g. arithmetic, relational, logical, and equality operators. Others might not be as generally useful, but can make your code simpler and more efficient in specific scenarios.

The conditional operator is a great replacement for simple if-else statements used only to assign one or the other value to the same variable.

```
if (compactMode)
{
    itemsPerRow = 5;
}
else
{
    itemsPerRow = 3;
}
```

The same result can be achieved using a single expression with the conditional operator.

```
itemsPerRow = compactMode ? 5 : 3;
```

This operator is especially convenient when used with simple expressions. Checking if a value is null would be another good example:

```
middleName = middleName != null ? middleName : "";
```

In this special case, the null-coalescing operator can be used instead.

```
middleName = middleName ?? "";
```

Unfortunately, it only works when we want to directly use the value being checked for null. If we want to access one of its members, we will still need the conditional operator.

```
count = list != null ? list.Count : 0;
```

To simplify such cases, the null conditional operator was introduced in C# 6.

```
count = list?.Count ?? 0;
```

It allows safe member access. If the left-hand side value is non-null, it accesses the member. Otherwise it just returns null avoiding the NullReferenceException which would be thrown when trying to access a member of a null-valued variable.

Its usage is not restricted to properties. It also works with fields, methods and even index access.

```
int? firstValue = list?[0];
```

The null conditional operator is also a great choice for thread-safe invoking of event handlers.

In earlier versions of C#, the event handler had to be stored in a local variable to be safe in multi-threaded scenarios. Otherwise its value could be changed by another thread after it was checked for null but before it was invoked, causing a NullReferenceException.

```csharp
public event PropertyChangedEventHandler PropertyChanged;

private void NotifyPropertyChanged(string propertyName)
{
    var handler = PropertyChanged;
    if (handler != null)
    {
        handler.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```

This whole block of code can be replaced with a single line if the null conditional operator is used:

```csharp
public event PropertyChangedEventHandler PropertyChanged;

private void NotifyPropertyChanged(string propertyName)
{
    PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```

The call is still thread-safe, i.e the generated code evaluates the variable only once. It then keeps the result in a temporary variable so that it cannot be changed afterwards.

Bitwise operators are specialized operators for bit manipulation of 32-bit (int and uint) and 64-bit (long and ulong) numeric values. Let's take advantage of binary literals and digit separators (both were added in C# 7.0) to see how they behave:

```csharp
int a = 0b00000000_00000000_00000000_00001111;
int b = 0b00000000_00000000_00000000_01010101;
```

The result of the bitwise AND operator will include the bits which are set in both operands.

```csharp
var and = a & b; // = 0b00000000_00000000_00000000_00001010
```

The result of the bitwise OR operator will include the bits which are set in at least one operand.
