You can see from these code snippets that the syntax of `stackalloc` is slightly unusual. It is followed immediately by the name of the data type you want to store (which must be a value type) and then by the number of items you need space for, in square brackets. The number of bytes allocated is this number multiplied by `sizeof(data type)`. The use of square brackets in the preceding code sample suggests an array, which is not too surprising. If you have allocated space for 20 `doubles`, then what you have is an array of 20 `doubles`. The simplest type of array that you can have is a block of memory that stores one element after another (see Figure 17-6).

![](bbox=[0.14, 0.21, 0.5, 0.49])

This diagram also shows the pointer returned by `stackalloc`, which is always a pointer to the allocated data type that points to the top of the newly allocated memory block. To use the memory block, you simply de-reference the returned pointer. For example, to allocate space for 20 `doubles` and then set the first element (element 0 of the array) to the value 3.0, write this:

```
double *pDoubles = stackalloc double[20];
*pDoubles = 3.0;
```

To access the next element of the array, you use pointer arithmetic. As described earlier, if you add 1 to a pointer, its value will be increased by the size of whatever data type it points to. In this case, that’s just enough to take you to the next free memory location in the block that you have allocated. Therefore, you can set the second element of the array (element number 1) to the value 8.4:

```
double *pDoubles = stackalloc double[20];
*pDoubles = 3.0;
*(pDoubles + 1) = 8.4;
```

By the same reasoning, you can access the element with index x of the array with the expression *(pDoubles + x).

Effectively, you have a means by which you can access elements of your array, but for general-purpose use, this syntax is too complex. Fortunately, C# defines an alternative syntax using square brackets. C# gives a very precise meaning to square brackets when they are applied to pointers; if the variable p is any pointer type and x is an integer, then the expression p[x] is always interpreted by the compiler as meaning *(p+x). This is true for all pointers, not only those initialized using `stackalloc`. With this shorthand notation, you now have a very convenient syntax for accessing your array. In fact, it means that you have exactly the same syntax for accessing one-dimensional, stack-based arrays as you do for accessing heap-based arrays that are represented by the System.Array class:

```
double* pDoubles = stackalloc double [20];
```