
The only difference between array names and pointer variables is that you cannot change the address an array name points to. For example, given the following definitions:

```
double readings[20], totals[20];
double *dptr;
```

These statements are legal:

```
dptr = readings; // Make dptr point to readings
dptr = totals; // Make dptr point to totals
```

But these are illegal:

```
readings = totals; // ILLEGAL! Cannot change readings
totals = dptr; // ILLEGAL! Cannot change totals
```

Array names are pointer constants. You can't make them point to anything but the array they represent.

## 10.4 Pointer Arithmetic

> CONCEPT: Some mathematical operations may be performed on pointers.

The contents of pointer variables may be changed with mathematical statements that perform addition or subtraction. This is demonstrated in Program 10-9. The first loop increments the pointer variable, stepping it through each element of the array. The second loop decrements the pointer, stepping it through the array backwards.

```
// This program uses a pointer to display
// the contents of an array.
#include <iostream>
using namespace std;

int main()
{
   const int SIZE = 8;
   int set[] = {5, 10, 15, 20, 25, 30, 35, 40};
   int *numPtr; // Pointer

   // Make numPtr point to the set array
   numPtr = set;

   // Use the pointer to display the array elements
   cout << "The numbers in set are:\n";
   for (int index = 0; index < SIZE; index++)
   {
      cout << *numPtr << " ";
      numPtr++;
   }
}
```

### Program 10-9 (continued)

```
// Display the array elements in reverse order
cout << "\nThe numbers in set backwards are:\n";
for (int index = 0; index < SIZE; index++)
{
    numPtr--;
    cout << *numPtr << " ";
}
return 0;
}
```

### Program Output

The numbers in set are:
5 10 15 20 25 30 35 40
The numbers in set backwards are:
40 35 30 25 20 15 10 5

> **NOTE:** Because `numPtr` is a pointer, the increment operator adds the size of one integer to `numPtr`, so it points to the next element in the array. Likewise, the decrement operator subtracts the size of one integer from the pointer.

Not all arithmetic operations may be performed on pointers. For example, you cannot use multiplication or division with pointers. The following operations are allowable:

- The ++ and -- operators may be used to increment or decrement a pointer variable.
- An integer may be added to or subtracted from a pointer variable. This may be performed with the + and - operators, or the += and -= operators.
- A pointer may be subtracted from another pointer.

## 10.5 Initializing Pointers

**CONCEPT:** Pointers may be initialized with the address of an existing object.

Remember that a pointer is designed to point to an object of a specific data type. When a pointer is initialized with an address, it must be the address of an object the pointer can point to. For instance, the following definition of `pint` is legal because `myValue` is an integer:

```
int myValue;
int *pint = &myValue;
```

The following is also legal because `ages` is an array of integers:

```
int ages[20];
int *pint = ages;
```

But the following definition of `pint` is illegal because `myFloat` is not an `int`:

```
float myFloat;
int *pint = &myFloat;    // Illegal!
```

Pointers may be defined in the same statement as other variables of the same type. The following declaration defines an integer variable, myValue, and then defines a pointer, pint, which is initialized with the address of myValue:

```
int myValue, *pint = &myValue;
```

And the following definition defines an array, readings, and a pointer, marker, which is initialized with the address of the first element in the array:

```
double readings[50], *marker = readings;
```

Of course, a pointer can only be initialized with the address of an object that has already been defined. The following is illegal because pint is being initialized with the address of an object that does not exist yet:

```
int *pint = &myValue; // Illegal!
int myValue;
```

In most computers, memory at address 0 is inaccessible to user programs because it is occupied by operating system data structures. This fact allows programmers to signify that a pointer variable does not point to a memory location accessible to the program by initializing the pointer to 0. For example, if ptrToint is a pointer to int, and ptrTofloat is a pointer to float, we can indicate that neither of them points to a legitimate address by assigning 0 to both:

```
int *ptrToint = 0;
float *ptrTofloat = 0;
```

Many header files, including iostream, fstream, and cstdlib, define a constant named NULL whose value is zero. Thus, assuming one of these header files has been included, the code can be written as

```
int *ptrToint = NULL;
float *ptrTofloat = NULL;
```

A pointer whose value is the address 0 is often called a null pointer.

## Checkpoint

- 10.1 Write a statement that displays the address of the variable count.

- 10.2 Write a statement defining a variable dPtr. The variable should be a pointer to a double.

- 10.3 List three uses of the * symbol in C++.

- 10.4 What is the output of the following program?

```
#include <iostream>
using namespace std;
int main()
{
   int x = 50, y = 60, z = 70;
   int *ptr;
   cout << x << " " << y << " " << z << endl;
   ptr = &x;
```

```
*ptr *= 10;
ptr = &y;
*ptr *= 5;
ptr = &z;
*ptr *= 2;
cout << x << " " << y << " " << z << endl;
return 0;
}
```

- 10.5 Rewrite the following loop so it uses pointer notation (with the indirection operator) instead of subscript notation.

```
for (int x = 0; x < 100; x++)
    cout << array[x] << endl;
```

- 10.6 Assume ptr is a pointer to an int and holds the address 12000. On a system with 4-byte integers, what address will be in ptr after the following statement?

```
ptr += 10;
```

- 10.7 Assume pint is a pointer variable. For each of the following statements, determine whether the statement is valid or invalid. For those that are invalid, explain why.

  - A) pint++;
  - B) --pint;
  - C) pint /= 2;
  - D) pint *= 4;
  - E) pint += x; // Assume x is an int.

- 10.8 For each of the following variable definitions, determine whether the statement is valid or invalid. For those that are invalid, explain why.

  - A) int ivar;
     int *iptr = &ivar;
  - B) int ivar, *iptr = &ivar;
  - C) float fvar;
     int *iptr = &fvar;
  - D) int nums[50], *iptr = nums;
  - E) int *iptr = &ivar;
     int ivar;

## 10.6 Comparing Pointers

**CONCEPT:** C++'s relational operators may be used to compare pointer values.

Pointers may be compared by using any of C++'s relational operators:

- > < == != >= <=

If one address comes before another address in memory, the first address is considered “less than” the second. In an array, all the elements are stored in consecutive memory locations,

### Figure 10-5

An array of five integers

| array[0] | array[1] | array[2] | array[3] | array[4] |
|---|---|---|---|---|
| 0x5A00 | 0x5A04 | 0x5A08 | 0x5A0C | 0x5A10 |
| (Addresses) | | | | |

Because the addresses grow larger for each subsequent element in the array, the following boolean expressions are all true:

```
&array[1] > &array[0]
array < &array[4]
array == &array[0]
&array[2] != &array[3]
```

> NOTE: Comparing two pointers is not the same as comparing the values the two pointers point to. For example, the following if statement compares the addresses stored in the pointer variables ptr1 and ptr2:
> 
> if (ptr1 < ptr2)
> 
> The following statement, however, compares the values that ptr1 and ptr2 point to:
> 
> if (*ptr1 < *ptr2)

The capability of comparing addresses gives you another way to be sure a pointer does not go beyond the boundaries of an array. Program 10-10 initializes the pointer numPtr with the starting address of the array set. The pointer numPtr is then stepped through the array set until the address it contains is equal to the address of the last element of the array. Then the pointer is stepped backwards through the array until it points to the first element.

### Program 10-10

```
// This program uses a pointer to display the contents
// of an integer array. It illustrates the comparison of
// pointers.
#include <iostream>
using namespace std;
int main()
{
    const int SIZE = 8;
    int set[ ] = {5, 10, 15, 20, 25, 30, 35, 40};
    int *numPtr = set;       // Make numPtr point to set

    cout << "The numbers in set are:\n";
    cout << *numPtr << " ";   // Display first element
```
