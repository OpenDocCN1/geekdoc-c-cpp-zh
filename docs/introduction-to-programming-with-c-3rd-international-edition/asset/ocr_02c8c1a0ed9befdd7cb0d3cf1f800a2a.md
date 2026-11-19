```
93 }
94
95 #endif
```

Since the internal array `elements` is dynamically created, a destructor must be provided to properly destroy the array to avoid memory leak (lines 42–46). Note that the array elements in Listing 12.4, GenericStack.h, are not allocated dynamically, so there is no need to provide a destructor in that case.

The `push(T value)` function (lines 60–65) adds a new element to the stack. This function first invokes `ensureCapacity()` (line 63), which ensures that there is a space in the array for the new element.

The `ensureCapacity()` function (lines 67–81) checks whether the array is full. If it is, create a new array that doubles the current array size, set the new array as the current array, copy the old array to the new array, and delete the old array (line 79). Please note that the syntax to destroy a dynamically created array is

```
delete [] elements; // Line 45
delete [] old; // Line 79
```

What happens if you mistakenly write the following?

```
delete elements; // Line 45
delete old; // Line 79
```

The program will compile and run fine for a stack of primitive-type values, but it is not correct for stack of objects. The statement `delete [] elements` first calls the destructor on each object in the `elements` array and then destroys the array, whereas the statement `delete elements` calls the destructor only on the first object in the array.

# 12.13 What is wrong if line 79 in Listing 12.7 ImprovedStack.h is replaced by `delete old;`

![](bbox=[0.755, 0.522, 0.825, 0.552])

# 12.6 The C++ vector Class

C++ contains a generic `vector` class for storing a list of objects.

You can use an array to store a collection of data such as strings and `int` values. There is a serious limitation: The array size is fixed when the array is created. C++ provides the `vector` class, which is more flexible than arrays. You can use a `vector` object just like an array, but a vector’s size can grow automatically if needed.

To create a vector, use the syntax: `vector<elementType> vectorName;`

For example, `vector<int> intVector;`

creates a vector to store `int` values.

`vector<string> stringVector;`

creates a vector to store `string` objects.

Figure 12.2 lists several frequently used functions in the vector class in a UML class diagram.

![](bbox=[0.755, 0.612, 0.825, 0.652])

![](bbox=[0.755, 0.672, 0.865, 0.722])