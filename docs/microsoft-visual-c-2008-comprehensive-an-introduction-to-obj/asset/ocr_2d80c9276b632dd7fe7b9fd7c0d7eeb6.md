# # CHAPTER FIVE

» When you work with array elements, you must ensure that the subscript you use remains in the range of 0 through length - 1. You can use the Length property, which is a member of the System.Array class, to automatically hold an array's length.

» You can use the foreach statement to cycle through every array element without using subscripts. With the foreach statement, you provide a temporary variable that automatically holds each array value in turn.

» When you want to determine whether some variable holds one of many possible valid values, you can compare the variable to a list of values in an array. If you set up a parallel array with the same number of elements and corresponding data, you can use the same subscript to access additional information.

» You can create parallel arrays to more easily perform a range match.

» The BinarySearch() method finds a requested value in a sorted array. The method returns -1 if the value is not found in the array; otherwise, it returns the array position of the sought value. You cannot use the BinarySearch() method if your array items are not arranged in ascending order; if the array holds duplicate values and you want to find all of them, or if you want to find a range match rather than an exact match.

» The Sort() method arranges array items in ascending order. The Reverse() method reverses the order of items in an array.

» C# supports multidimensional arrays—those that require multiple subscripts to access the array elements. The most commonly used multidimensional arrays are two-dimensional arrays that are rectangular. Two-dimensional arrays have two or more columns of values for each row. In a rectangular array, each row has the same number of columns. C# also supports jagged arrays, which are arrays of arrays.

# # KEY TERMS

An **array** is a list of data items that all have the same data type and the same name, but are distinguished from each other by a subscript or index.

The keyword **new** is also known as the **new operator**; it is used to create objects.

Each object in an array is an **array element**.

A **subscript** (also called an **index**) is an integer contained within square brackets that indicates the position of one of an array's elements.

An **initializer list** is the list of values provided for an array.

The class **System.Array** defines fields and methods that belong to every array.

The **Length property** is a member of the `System.Array` class that automatically holds an array's length.

The **foreach statement** is used to cycle through every array element without using a subscript.

A temporary **iteration variable** holds each array value in turn in a `foreach` statement.

A **parallel array** has the same number of elements as another array and corresponding data.

A **range match** determines the pair of limiting values between which a value falls.