
### Step 1: Before main calls cubeByValue:

```cpp
int main()
{
    int number = 5;
}
number = cubeByValue( number );
```

### Step 2: Alter cubeByValue receives the call:

```cpp
int main()
{
    int number = 5;
    number = cubeByValue( number );
}
```

```cpp
int cubeByValue( int n )
{
    return n * n * n;
}
```

### Step 3: Alter cubeByValue cubes parameter n and before cubeByValue returns to main.

```cpp
int main()
{
    int number = 5;
    number = cubeByValue( number );
}
```

```cpp
int cubeByValue( int n )
{
    return n * n * n;
}
```

### Step 4: Alter cubeByValue returns to main and before assigning the result to number:

```cpp
int main()
{
    int number = 5;
    number = cubeByValue( number );
}
```

### Step 5: Alter main completes the assignment to number:

```cpp
int main()
{
    int number = 5;
    number = cubeByValue( number );
}
```

### Step 1: Before main calls cubeByReference.

```cpp
int main()
{
   int number = 5;
   cubeByReference( &number );
}
```

### Step 2: Alter cubeByReference receives the call and before *nPtr is cubed:

```cpp
int main()
{
   int number = 5;
   cubeByReference( &number );
}

void cubeByReference( int *nPtr )
{
   *nPtr = *nPtr * *nPtr * *nPtr;
}
```

### Step 3: Before *nPtr is assigned the result of the calculation 5 * 5 * 5:

```cpp
int main()
{
   int number = 5;
   cubeByReference( &number );
}

void cubeByReference( int *nPtr )
{
   *nPtr = *nPtr * *nPtr * *nPtr;
}
```

### Step 4: Alter *nPtr is assigned 125 and before program control returns to main

```cpp
int main()
{
   int number = 5;
   cubeByReference( &number );
}

void cubeByReference( int *nPtr )
{
   *nPtr = *nPtr * *nPtr * *nPtr;
}
```

### Step 5: Alter cubeByReference returns to main:

```cpp
int main()
{
   int number = 5;
   cubeByReference( &number );
}
```

## 8.5 Built-In Arrays

In Chapter 7, we used the array class template to represent fixed-size lists and tables of values. We also used the vector class template, which is similar to array, but can also grow (or shrink as you'll see in Chapter 15) dynamically to accommodate more or fewer elements. Here we present built-in arrays, which are also fixed-size data structures.

### Declaring a Built-In Array

To specify the type of the elements and the number of elements required by a built-in array, use a declaration of the form:

```cpp
type arrayName [ arraySize ];
```

The compiler reserves the appropriate amount of memory. The arraySize must be an integer constant greater than zero. For example, to tell the compiler to reserve 12 elements for built-in array of ints named c, use the declaration

```cpp
int c[ 12 ]; // c is a built-in array of 12 integers
```

### Accessing a Built-In Array's Elements

As with array objects, we use the subscript ([]) operator to access the individual elements of a built-in array. Recall from Chapter 7 that the subscript ([]) operator does not provide bounds checking for array objects—this is also true for built-in arrays.

### Initializing Built-In Arrays

You can initialize the elements of a built-in array using an initializer list. For example,

```cpp
int n[ 5 ] = { 50, 20, 30, 10, 40 };
```

creates a built-in array of five ints and initializes them to the values in the initializer list. If you provide fewer initializers than the number of elements, the remaining elements are value-initialized—fundamental numeric types are set to 0, bools are set to false, pointers are set to nullptr and class objects are initialized by their default constructors. If you provide too many initializers a compilation error occurs. The new C++11 list-initialization syntax that we introduced in Chapter 4 is based on the built-in array initializer-list syntax.

If a built-in array's size is omitted from a declaration with an initializer list, the compiler sizes the built-in array to the number of elements in the initializer list. For example,

```cpp
int n[] = { 50, 20, 30, 10, 40 };
```

creates a five-element array.

> **Error-Prevention Tip 8.3**
> Always specify a built-in array's size, even when providing an initializer list. This enables the compiler to ensure that you do not provide too many initializers.

### Passing Built-In Arrays to Functions

The value of a built-in array's name is implicitly convertible to the address of the built-in array's first element. So arrayName is implicitly convertible to &arrayName[0]. For this reason,
you don’t need to take the address (&) of a built-in array to pass it to a function—you simply pass the built-in array’s name. As you saw in Section 8.4, a function that receives a pointer to a variable in the caller can modify that variable in the caller. For built-in arrays, this means that the called function can modify all the elements of a built-in array in the caller—unless the function precedes the corresponding built-in array parameter with const to indicate that the elements should not be modified.

> **Software Engineering Observation 8.1**
> Applying the const type qualifier to a built-in array parameter in a function definition to prevent the original built-in array from being modified in the function body is another example of the principle of least privilege. Functions should not be given the capability to modify a built-in array unless it’s absolutely necessary.

### Declaring Built-In Array Parameters

You can declare a built-in array parameter in a function header, as follows:

```cpp
int sumElements( const int values[], const size_t numberOfElements )
```

which indicates that the function’s first argument should be a one-dimensional built-in array of ints that should not be modified by the function. Unlike array objects, built-in arrays don’t know their own size, so a function that processes a built-in array should have parameters to receive both the built-in array and its size.

The preceding header can also be written as:

```cpp
int sumElements( const int *values, const size_t numberOfElements )
```

The compiler does not differentiate between a function that receives a pointer and a function that receives a built-in array. This, of course, means that the function must “know” when it’s receiving a built-in array or simply a single variable that’s being passed by reference. When the compiler encounters a function parameter for a one-dimensional built-in array of the form const int values[], the compiler converts the parameter to the pointer notation const int *values (that is, “values is a pointer to an integer constant”). These forms of declaring a one-dimensional built-in array parameter are interchangeable—for clarity you should use the [] notation when the function expects a built-in array argument.

### C++11: Standard Library Functions begin and end

In Section 7.7, we showed how to sort an array object with the C++ Standard Library function sort. We sorted an array of strings called colors as follows:

```cpp
sort( colors.begin(), colors.end() ); // sort contents of colors
```

The array class’s begin and end functions specified that the entire array should be sorted. Function sort (and many other C++ Standard Library functions) can also be applied to built-in arrays. For example, to sort the built-in array n shown earlier in this section, you can write:

```cpp
sort( begin( n ), end( n ) ); // sort contents of built-in array n
```

C++11’s new begin and end functions (from header <iterator>) each receive a built-in array as an argument and return a pointer that can be used to represent ranges of elements to process in C++ Standard Library functions like sort.

### Built-In Array Limitations

Built-in arrays have several limitations:

- They cannot be compared using the relational and equality operators—you must use a loop to compare two built-in arrays element by element.
- They cannot be assigned to one another.
- They don't know their own size—a function that processes a built-in array typically receives both the built-in array's name and its size as arguments.
- They don't provide automatic bounds checking—you must ensure that array-access expressions use subscripts that are within the built-in array's bounds.

Objects of class templates array and vector are safer, more robust and provide more capabilities than built-in arrays.

### Sometimes Built-In Arrays Are Required

In contemporary C++ code, you should use the more robust array (or vector) objects to represent lists and tables of values. However, there are cases in which built-in arrays must be used, such as processing a program's command-line arguments. You supply command-line arguments to a program by placing them after the program's name when executing it from the command line. Such arguments typically pass options to a program. For example, on a Windows computer, the command

```cpp
dir / p
```

uses the /p argument to list the contents of the current directory, pausing after each screen of information. Similarly, on Linux or OS X, the following command uses the -1a argument to list the contents of the current directory with details about each file and directory:

```cpp
ls -1a
```

Command-line arguments are passed to main as a built-in array of pointer-based strings (Section 8.10). Appendix F shows how to process command-line arguments.

## 8.6 Using const with Pointers

Recall that const enables you to inform the compiler that the value of a particular variable should not be modified. Many possibilities exist for using (or not using) const with function parameters, so how do you choose the most appropriate? Let the principle of least privilege be your guide. Always give a function enough access to the data in its parameters to accomplish its specified task, but no more. This section discusses how to combine const with pointer declarations to enforce the principle of least privilege.

Chapter 6 explained that when an argument is passed by value, a copy of the argument is passed to the function. If the copy is modified in the called function, the original value in the caller does not change. In some instances, even the copy of the argument's value should not be altered in the called function.

Consider a function that takes a pointer to the initial element of a built-in array and the array's size as arguments and subsequently displays the built-in array's elements. Such a function should loop through the elements and output each individually. The built-in array's size is used in the function's body to determine the highest subscript so the loop can terminate when the displaying completes. The size does not need to change in the
