
## DISPLAY 9.6 A Dynamic Array (part 1 of 2)

```cpp
//Sorts a list of numbers entered at the keyboard.
#include <iostream>
#include <cstddef>
#include <cstdlib>

typedef int* IntArrayPtr;

void fill_array(int a[], int size);
//Precondition: size is the size of the array a.
//Postcondition: a[0] through a[size-1] have been
//filled with values read from the keyboard.

void sort(int a[], int size);
//Precondition: size is the size of the array a.
//The array elements a[0] through a[size-1] have values.
//Postcondition: The elements of a[0] through a[size-1] have been rearranged
//so that a[0] <= a[1] <= ... <= a[size-1].

int main( )
{
using namespace std;
cout << "This program sorts numbers from lowest to highest.\n";

int array_size;
cout << "How many numbers will be sorted? ";
cin >> array_size;

IntArrayPtr a;
a = new int[array_size];

fill_array(a, array_size);
sort(a, array_size);

cout << "In sorted order the numbers are:\n";
for (int index = 0; index < array_size; index++)
cout << a[index] << " ";
cout << endl;

delete [] a;

return 0;
}

//Uses the library iostream:
void fill_array(int a[], int size)
{
```

> Ordinary array parameters

> The dynamic array a is used like an ordinary array

## DISPLAY 9.6 A Dynamic Array (part 2 of 2)

```cpp
using namespace std;
cout << "Enter " << size << " integers.\n";
for (int index = 0; index < size; index++)
    cin >> a[index];
}
void sort(int a[], int size)
```

> <Any implementation of sort may be used. This may or may not require some additional function definitions. The implementation need not even know that sort will be called with a dynamic array. For example, you can use the implementation in Display 7.12 (with suitable adjustments to parameter names).>

things with dynamic variables, you would want such a `delete` statement so that the memory used by this dynamic array is returned to the freestore. The `delete` statement for a dynamic array is similar to the `delete` statement you saw earlier, except that with a dynamic array you must include an empty pair of square brackets, like so:

```cpp
delete [] a;
```

The square brackets tell C++ that a dynamic array variable is being eliminated, so the system checks the size of the array and removes that many indexed variables. If you omit the square brackets, you would be telling the computer to eliminate only one variable of type `int`. For example,

```cpp
delete a;
```

is not legal, but the error is not detected by most compilers. The ANSI C++ standard says that what happens when you do this is “undefined.” That means the author of the compiler can have you do anything that is inconvenient—convenient for the compiler writer, not for you. Even if it does something useful, you have no guarantee that either the next version of that compiler or any other compiler you compile this code with will do the same thing. The moral is simple: Always use the

```cpp
delete [] array_ptr;
```

syntax when you are deleting memory that was allocated with something like

```cpp
array_ptr = new MyType[37];
```

You create a dynamic array with a call to `new` using a pointer, such as the pointer in Display 9.6. After the call to `new` you should not assign any other pointer value to this pointer variable, because that can confuse the system when the memory for the dynamic array is returned to the freestore with a call to `delete`.

## How to Use a Dynamic Array

- Define a pointer type: Define a type for pointers to variables of the same type as the elements of the array. For example, if the dynamic array is an array of `double`, you might use the following:
- `typedef double* DoubleArrayPtr;`

- Declare a pointer variable: Declare a pointer variable of this defined type. The pointer variable will point to the dynamic array in memory and will serve as the name of the dynamic array.
- `DoubleArrayPtr a;`

- Call new: Create a dynamic array using the new operator:
- `a = new double[array_size];`

The size of the dynamic array is given in square brackets as in the example above. The size can be given using an `int` variable or other `int` expression. In the example above, `array_size` can be a variable of type `int` whose value is determined while the program is running.

- Use like an ordinary array: The pointer variable, such as `a`, is used just like any ordinary array. For example, the indexed variables are written in the usual way: `a[0]`, `a[1]`, and so forth. The pointer variable should not have any other pointer value assigned to it, but should be used like an array variable.

- Call delete(): When your program is finished with the dynamic variable, use `delete` and empty square brackets along with the pointer variable to eliminate the dynamic array and return the storage that it occupies to the freestore for reuse. For example:
- `delete [] a;`

Dynamic arrays are created using `new` and a pointer variable. When your program is finished using a dynamic array, you should return the array memory to the freestore with a call to `delete`. Other than that, a dynamic array can be used just like any other array.

## SELF-TEST EXERCISES

- 9. Write a type definition for pointer variables that will be used to point to dynamic arrays. The array elements are to be of type `char`. Call the type `CharArray`.

- 10. Suppose your program contains code to create a dynamic array as follows:
```cpp
int *entry;
entry = new int[10];
```
so that the pointer variable entry is pointing to this dynamic array. Write code to fill this array with ten numbers typed in at the keyboard.

- 11. Suppose your program contains code to create a dynamic array as in Self-Test Exercise 10, and suppose the pointer variable entry has not had its (pointer) value changed. Write code to destroy this new dynamic array and return the memory it uses to the freestore.

- 12. What is the output of the following code fragment? The code is assumed to be embedded in a correct and complete program.

```cpp
int a[10];
int *p = a;
int i;
for (i = 0; i < 10; i++)
    a[i] = i;
for (i = 0; i < 10; i++)
    cout << p[i] << " ";
cout << endl;
```

- 13. What is the output of the following code fragment? The code is assumed to be embedded in a correct and complete program.

```cpp
int array_size = 10;
int *a = new int [array_size];
int *p = a;
int i;
for (i = 0; i < array_size; i++)
    a[i] = i;
p[0] = 10;
for (i = 0; i < array_size; i++)
    cout << a[i] << " ";
cout << endl;
```

## Pointer Arithmetic (Optional)

There is a kind of arithmetic you can perform on pointers, but it is an arithmetic of addresses, not an arithmetic of numbers. For example, suppose your program contains the following code:

```cpp
typedef double* DoublePtr;
DoublePtr d;
d = new double[10];
```

After these statements, d contains the address of the indexed variable d[0]. The expression d + 1 evaluates to the address of d[1], d + 2 is the address of d[2], and so forth. Notice that although the value of d is an address and an address is a number, d + 1 does not simply add 1 to the number in d. If a variable is of type double requires 8 bytes (eight memory locations) and d contains the address 2001, then d + 1 evaluates to the memory address 2009. Of course, the type double can be replaced by any other type and then pointer addition moves in units of variables for that type.

This pointer arithmetic gives you an alternative way to manipulate arrays. For example, if array_size is the size of the dynamic array pointed to by d, then the following will output the contents of the dynamic array:

```cpp
for (int i = 0; i < array_size; i++)
    cout << *(d + i) << " ";
```

This code is equivalent to the following:

```cpp
for(int i = 0; i < array_size; i++)
    cout << d[i] << " ";
```

You may not perform multiplication or division of pointers. All you can do is add an integer to a pointer, subtract an integer from a pointer, or subtract two pointers of the same type. When you subtract two pointers, the result is the number of indexed variables between the two addresses. Remember, for subtraction of two pointer values, these values must point into the same array! It makes little sense to subtract a pointer that points into one array from another pointer that points into a different array. You can use the increment and decrement operators ++ and --. For example, d++ will advance the value of d so that it contains the address of the next indexed variable, and d-- will change d so that it contains the address of the previous indexed variable.

## SELF-TEST EXERCISES

These exercises apply to the optional section on pointer arithmetic.

- 14. What is the output of the following code fragment? The code is assumed to be embedded in a correct and complete program.

```cpp
int array_size = 10;
int *a;
a = new int[array_size];
int i;
for (i = 0; i < array_size; i++)
    *(a + i) = i;
for (i = 0; i < array_size; i++)
    cout << a[i] << " ";
cout << endl;
```
