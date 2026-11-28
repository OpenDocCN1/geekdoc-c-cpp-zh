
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

A local pointer variable that has not been initialized does not hold a valid address, and an attempt to use such a pointer will result in execution-time errors. The convention in older versions of C++ is to assign the address 0 to a pointer that does not currently point to a valid memory location:

```
int *ptrToInt = 0;
double *ptrToDouble = 0;
```

In many computers, the address 0 is occupied by operating system data and is not accessible to user programs. This makes 0 a safe choice for a value that indicates an invalid memory location.

Many header files, including iostream, fstream, and cstdlib, define a constant named NULL to represent the pointer value 0. Assuming one of these header files has been included, we can rewrite the above code as

```
int *ptrToInt = NULL;
double *ptrToDouble = NULL;
```

Many people prefer this latter form because NULL is clearly recognized as denoting the address 0 rather than the integer 0. Regardless, a pointer whose value is 0 is called a null pointer. C++ 11 defines the keyword nullptr to indicate an invalid memory address:

```
int *ptrToInt = nullptr;
double *ptrToDouble = nullptr;
```

You can test a pointer p against 0, NULL, or nullptr to determine if it points to a valid address using equality-testing operators != and ==. For example,

```
if (p != nullptr) { // use the pointer p ... }
if (p != NULL) { // use the pointer p ... }
if (p != 0) { // use the pointer p ... }
```

The pointer will only be used if it does not evaluate to 0, so each of the above tests is equivalent to

```
if (p) { // use the pointer p ... }
```

In C++ 11, putting an empty pair of braces { } at the end of a variable definition initializes the variable to its default value. The default value for numeric types such as int, long, and double is zero, while the default value for pointer types is nullptr. Thus, the following definitions

```
int myInt = 0;
double myDouble = 0.0;
int *ptrToInt = nullptr;
```

are equivalent to

```
int myInt{};
double myDouble{};
int *ptrToInt{};
```

It is important to be able to check at a glance whether a pointer has been assigned a correct value. For this reason, pointers should always be initialized or assigned a value close to where they are defined. Also, a pointer that is no longer pointing to a valid location should be assigned a value of nullptr unless the pointer is going out of scope or the program is about to terminate.

![](img/b0fd593dc94af7459b788a558d2ae110_692_0.png)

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
   int *ptr = nullptr;

   cout << x << " " << y << " " << z << endl;
   ptr = &x;
   *ptr = 10;
   ptr = &y;
   *ptr = 5;
   ptr = &z;
   *ptr = 2;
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

10.7 Assume pint is a pointer variable. For each of the following statements, determine whether the statement is valid or invalid. For those that are invalid, explain why.
- A) pint++;
- B) --pint;
- C) pint /= 2;
- D) pint *= 4;
- E) pint += x; // Assume x is an int.

10.8 For each of the following variable definitions, determine whether the statement is valid or invalid. For those that are invalid, explain why.
- A) int ivar;
   int *iptr = &ivar;
- B) int ivar, *iptr = &ivar;
- C) float fvar;
   int *iptr = &fvar;
- D) int *iptr = &fvar;
   int nums[50], *iptr = nums;
- E) int *iptr = &ivar;
   int ivar;

## 10.6 Comparing Pointers

CONCEPT: C++'s relational operators may be used to compare pointer values.

Pointers may be compared by using any of C++'s relational operators:
> < == != >= <=

If one address comes before another address in memory, the first address is considered “less than” the second. In an array, all the elements are stored in consecutive memory locations, so the address of element 1 is greater than the address of element 0. This is illustrated in Figure 10-5.

### Figure 10-5

![](img/b0fd593dc94af7459b788a558d2ae110_693_0.png)

Because the addresses grow larger for each subsequent element in the array, the following Boolean expressions are all true:

```
&array[1] > &array[0]
array < &array[4]
array == &array[0]
&array[2] != &array[3]
```

> > **NOTE:** Comparing two pointers is not the same as comparing the values the two pointers point to. For example, the following if statement compares the addresses stored in the pointer variables ptr1 and ptr2:
> >
> > `if (ptr1 < ptr2)`
> >
> > The following statement, however, compares the values that ptr1 and ptr2 point to:
> >
> > `if (*ptr1 < *ptr2)`

The capability of comparing addresses gives you another way to be sure a pointer does not go beyond the boundaries of an array. Program 10-10 initializes the pointer numPtr with the starting address of the array set. The pointer numPtr is then stepped through the array set until the address it contains is equal to the address of the last element of the array. Then the pointer is stepped backwards through the array until it points to the first element.

### Program 10-10

```
1 // This program uses a pointer to display the contents
2 // of an integer array. It illustrates the comparison of
3 // pointers.
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9 const int SIZE = 8;
10 int set[] = {5, 10, 15, 20, 25, 30, 35, 40};
11 int *numPtr = set; // Make numPtr point to set
12
13 cout << "The numbers in set are:\n";
14 cout << *numPtr << " "; // Display first element
15 while (numPtr < &set[SIZE-1])
16 {
17 // Advance numPtr to the next element
18 numPtr++;
19 // Display the value pointed to by numPtr
20 cout << *numPtr << " ";
21 }
22
23 // Display the numbers in reverse order
24 cout << "\n\nThe numbers in set backwards are:\n";
25 cout << *numPtr << " "; // Display last element
26 while (numPtr > set)
27 {
28 // Move backward to the previous element
29 numPtr--;
30 // Display the value pointed to by numPtr
31 cout << *numPtr << " ";
32 }
33 return 0;
34 }
```

### Program 10-10 (continued)

```
Program Output
The numbers in set are:
5 10 15 20 25 30 35 40
The numbers in set backwards are:
40 35 30 25 20 15 10 5
```

Most comparisons involving pointers compare a pointer to 0, NULL, or nullptr to determine whether the pointer points to a legitimate address. For example, assuming that ptrToInt has been defined as a pointer to int, the code

```
if (ptrToInt != nullptr)
    cout << *ptrToInt;
else
    cout << "null pointer";
```

prints the integer pointed to only after verifying that ptrToInt is not a null pointer.

## 10.7 Pointers as Function Parameters

> CONCEPT: A pointer can be used as a function parameter. It gives the function access to the original argument, much like a reference parameter does.

In Chapter 6 you were introduced to the concept of reference variables being used as function parameters. A reference variable acts as an alias to the original variable used as an argument. This gives the function access to the original argument variable, allowing it to change the variable's contents. When a variable is passed into a reference parameter, the argument is said to be passed by reference.

An alternative to passing an argument by reference is to use a pointer variable as the parameter. Admittedly, reference variables are much easier to work with than pointers. Reference variables hide all the “mechanics” of dereferencing and indirection. You should still learn to use pointers as function arguments, however, because some tasks, especially when dealing with C-strings, are best done with pointers.* Also, the C++ library has many functions that use pointers as parameters.

Here is the definition of a function that uses a pointer parameter:

```
void doubleValue(int *val)
{
    *val *= 2;
}
```

* It is also important to learn the technique in case you ever have to write a C program. In C, the only way to get the effect of pass by reference is to use a pointer
