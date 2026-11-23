
There is also an alternative version of new, which will not throw an exception. Instead, it will return nullptr, similar to the behavior of malloc() in C. The syntax for using this version is as follows:

```cpp
int* ptr = new(nothrow) int;
```

Of course, you still have the same problem as the version that throws an exception—what do you do when the result is nullptr? The compiler doesn't require you to check the result, so the nothrow version of new is more likely to lead to other bugs than the version that throws an exception. For this reason, it's suggested that you use the standard version of new. If out-of-memory recovery is important to your program, the techniques covered in Chapter 14 give you all the tools you need.

## Arrays

Arrays package multiple variables of the same type into a single variable with indices. Working with arrays quickly becomes natural to a novice programmer because it is easy to think about values in numbered slots. The in-memory representation of an array is not far off from this mental model.

### Arrays of Basic Types

When your program allocates memory for an array, it is allocating contiguous pieces of memory, where each piece is large enough to hold a single element of the array. For example, a local array of five ints can be declared on the stack as follows:

```cpp
int myArray[5];
```

Figure 7-5 shows the state of memory after the array is created. When creating arrays on the stack, the size must be a constant value known at compile time.

> NOTE Some compilers allow variable-sized arrays on the stack. This is not a standard feature of C++, so I recommend cautiously backing away when you see it.

![](img/824a9160aaa61f71870f6e44ff1591b0_206_0.png)

FIGURE 7-5

Declaring arrays on the heap is no different, except that you use a pointer to refer to the location of the array. The following code allocates memory for an array of five ints and stores a pointer to the memory in a variable called myArrayPtr:

```cpp
int* myArrayPtr = new int[5];
```

![](img/824a9160aaa61f71870f6e44ff1591b0_207_0.png)

FIGURE 7-6

As Figure 7-6 illustrates, the heap-based array is similar to the stack-based array, but in a different location. The myArrayPtr variable points to the 0th element of the array.

Each call to new[] should be paired with a call to delete[] to clean up the memory. For example,

```cpp
delete [] myArrayPtr;
myArrayPtr = nullptr;
```

The advantage of putting an array on the heap is that you can define its size at run time. For example, the following code snippet receives a desired number of documents from a hypothetical function named askUserForNumberOfDocuments() and uses that result to create an array of Document objects.

```cpp
Document* createDocArray() {
    size_t numDocs = askUserForNumberOfDocuments();
    Document* docArray = new Document[numDocs];
    return docArray;
}
```

Remember that each call to new[] should be paired with a call to delete[], so in this example, it's important that the caller of createDocArray() uses delete[] to clean up the returned memory. Another problem is that C-style arrays don't know their size; thus callers of createDocArray() have no idea how many elements there are in the returned array!

In the preceding function, docArray is a dynamically allocated array. Do not get this confused with a dynamic array. The array itself is not dynamic because its size does not change once it is allocated. Dynamic memory lets you specify the size of an allocated block at run time, but it does not automatically adjust its size to accommodate the data.

> NOTE There are data structures, such as Standard Library containers, that do dynamically adjust their size and that do know their actual size. You should use these containers instead of C-style arrays because they are much safer to use.

There is a function in C++ called realloc(), which is a holdover from the C language. Do not use it! In C, realloc() is used to effectively change the size of an array by allocating a new block of memory of the new size, copying all of the old data to the new location, and deleting the original block. This approach is extremely dangerous in C++ because user-defined objects will not respond well to bitwise copying.

> WARNING Do not use realloc() in C++! It is not your friend.

### Arrays of Objects

Arrays of objects are no different than arrays of simple types. When you use new[] to allocate an array of N objects, enough space is allocated for N contiguous blocks where each block is large enough for a single object. Using new[], the zero-argument (= default) constructor for each of the objects is automatically called. In this way, allocating an array of objects using new[] returns a pointer to an array of fully formed and initialized objects.

For example, consider the following class:

```cpp
class Simple
{
public:
    Simple() { cout << "Simple constructor called." << endl; }
    ~Simple() { cout << "Simple destructor called." << endl; }
};
```

If you allocate an array of four objects, the Simple constructor is called four times.

```cpp
Simple* mySimpleArray = new Simple[4];
```

The memory diagram for this array is shown in Figure 7-7. As you can see, it is no different than an array of basic types.

![](img/824a9160aaa61f71870f6e44ff1591b0_208_0.png)

### Deleting Arrays

As mentioned earlier, when you allocate memory with the array version of new (new[]), you must release it with the array version of delete (delete[]). This version automatically destructs the objects in the array in addition to releasing the memory associated with them.

```cpp
Simple* mySimpleArray = new Simple[4];
// Use mySimpleArray ...
delete [] mySimpleArray;
mySimpleArray = nullptr;
```

If you do not use the array version of delete, your program may behave in odd ways. With some compilers, only the destructor for the first element of the array will be called because the compiler only knows that you are deleting a pointer to an object, and all the other elements of the array will become orphaned objects. With other compilers, memory corruption may occur because new and new[] can use completely different memory allocation schemes.

> **WARNING** Always use delete on anything allocated with new, and always use delete[] on anything allocated with new[].

Of course, the destructors are only called if the elements of the array are objects. If you have an array of pointers, you still need to delete each object pointed to individually just as you allocated each object individually, as shown in the following code:

```cpp
const size_t size = 4;
Simple** mySimplePtrArray = new Simple*[size];
// Allocate an object for each pointer.
for (size_t i = 0; i < size; i++) { mySimplePtrArray[i] = new Simple(); }
// Use mySimplePtrArray ...
// Delete each allocated object.
for (size_t i = 0; i < size; i++) { delete mySimplePtrArray[i]; }
// Delete the array itself.
delete [] mySimplePtrArray;
mySimplePtrArray = nullptr;
```

> **WARNING** In modern C++ you should avoid using raw C-style pointers. Instead of storing plain-old dumb pointers in C-style arrays, you should store smart pointers in modern Standard Library containers. Such smart pointers are discussed later in this chapter, and will automatically deallocate the memory associated with them at the right time.

## Multi-dimensional Arrays

Multi-dimensional arrays extend the notion of indexed values to multiple indices. For example, a Tic-Tac-Toe game might use a two-dimensional array to represent a three-by-three grid. The following example shows such an array declared on the stack, zero-initialized, and accessed with some test code:

```cpp
char board[3][3] {};
// Test code
board[0][0] = 'X'; // X puts marker in position (0,0).
board[2][1] = 'O'; // O puts marker in position (2,1).
```

You may be wondering whether the first subscript in a two-dimensional array is the x-coordinate or the y-coordinate. The truth is that it doesn't really matter, as long as you are consistent. A four-by-seven grid could be declared as `char board[4][7]` or `char board[7][4]`. For most applications, it is easiest to think of the first subscript as the x-axis and the second as the y-axis.

### Multi-dimensional Stack Arrays

In memory, a stack-based two-dimensional array looks like Figure 7-8. Because memory doesn't have two axes (addresses are merely sequential), the computer represents a two-dimensional array just like a one-dimensional array. The difference is in the size of the array and the method used to access it.

![](img/824a9160aaa61f71870f6e44ff1591b0_210_0.png)

The size of a multi-dimensional array is all of its dimensions multiplied together, then multiplied by the size of a single element in the array. In Figure 7-8, the three-by-three board is 3 x 3 x 1 = 9 bytes, assuming that a character is 1 byte. For a four-by-seven board of characters, the array would be 4 x 7 x 1 = 28 bytes.
