
If you add one to numbers, you are actually adding 1 * sizeof(short) to numbers. If you add two to numbers, the result is numbers + 2 * sizeof(short), and so forth. On a PC, this means the following are true because short integers typically use 2 bytes:

- *(numbers + 1) is the value at address numbers + 1 * 2
- *(numbers + 2) is the value at address numbers + 2 * 2
- *(numbers + 3) is the value at address numbers + 3 * 2

and so forth.

This automatic conversion means that an element in an array can be retrieved by using its subscript or by adding its subscript to a pointer to the array. If the expression *numbers, which is the same as *(numbers + 0), retrieves the first element in the array, then *(numbers + 1) retrieves the second element. Likewise, *(numbers + 2) retrieves the third element, and so forth. Figure 10-4 shows the equivalence of subscript notation and pointer notation.

### Figure 10-4

![](img/b0fd593dc94af7459b788a558d2ae110_686_0.png)

> NOTE: The parentheses are critical when adding values to pointers. The * operator has precedence over the + operator, so the expression *numbers + 1 is not equivalent to *(numbers + 1). The expression *numbers + 1 adds one to the contents of the first element of the array, while *(numbers + 1) adds one to the address in numbers, then dereferences it.

Program 10-6 shows the entire contents of the array being accessed, using pointer notation.

### Program 10-6

```
1 // This program processes an array using pointer notation.
2 #include <iostream>
3 using namespace std;
4 
5 int main()
6 {
7    const int SIZE = 5;   // Size of the array
8    int numbers[SIZE];    // Array of integers
9 
10   // Get values to store in the array
11   // Use pointer notation instead of subscripts
12   cout << "Enter " << SIZE << " numbers: ";
13   for (int count = 0; count < SIZE; count++)
14      cin >> *(numbers + count);
```

### Program 10-6 (continued)

```
// Display the values in the array
// Use pointer notation instead of subscripts
cout << "Here are the numbers you entered:\n";
for (int count = 0; count < SIZE; count++)
    cout << *(numbers + count) << " ";
cout << endl;
return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter 5 numbers: 5 10 15 20 25[Enter]
Here are the numbers you entered:
5 10 15 20 25

When working with arrays, remember the following rule:

array[index] is equivalent to *(array + index)

> **WARNING!** Remember that C++ performs no bounds checking with arrays.
> When stepping through an array with a pointer, it's possible to give the pointer an
> address outside of the array.

To demonstrate just how close the relationship is between array names and pointers,
look at Program 10-7. It defines an array of doubles and a double pointer, which is
assigned the starting address of the array. Not only is pointer notation then used with
the array name, but subscript notation is used with the pointer!

### Program 10-7

```
// This program uses subscript notation with a pointer
// variable and pointer notation with an array name.
#include <iostream>
#include <iomanip>
using namespace std;
int main()
{
   const int NUM_COINS = 5;
   double coins[NUM_COINS] = {0.05, 0.1, 0.25, 0.5, 1.0};
   double *doublePtr; // Pointer to a double
   // Assign the address of the coins array to doublePtr
   doublePtr = coins;
   // Display the contents of the coins array
   // Use subscripts with the pointer!
   cout << setprecision(2);
   cout << "Here are the values in the coins array:\n";
   for (int count = 0; count < NUM_COINS; count++)
      cout << doublePtr[count] << " ";
```

### Program 10-7 (continued)

// Display the contents of the coins array again, but
// this time use pointer notation with the array name!
cout << "\nAnd here they are again:\n";
for (int count = 0; count < NUM_COINS; count++)
    cout << *(coins + count) << " ";
cout << endl;
return 0;
}
```

### Program Output

Here are the values in the coins array:
0.05 0.1 0.25 0.5 1
And here they are again:
0.05 0.1 0.25 0.5 1

Notice that the address operator is not needed when an array's address is assigned to a pointer. Since the name of an array is already an address, use of the & operator would be incorrect. You can, however, use the address operator to get the address of an individual element in an array. For instance, &numbers[1] gets the address of numbers[1]. This technique is used in Program 10-8.

### Program 10-8

```
// This program uses the address of each element in the array.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const int NUM_COINS = 5;
   double coins[NUM_COINS] = {0.05, 0.1, 0.25, 0.5, 1.0};
   double *doublePtr; // Pointer to a double

   // Use the pointer to display the values in the array
   cout << setprecision(2);
   cout << "Here are the values in the coins array:\n";
   for (int count = 0; count < NUM_COINS; count++)
   {
      doublePtr = &coins[count];
      cout << *doublePtr << " ";
   }
   cout << endl;
   return 0;
}
```

### Program Output

Here are the values in the coins array:
0.05 0.1 0.25 0.5 1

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

CONCEPT: Some mathematical operations may be performed on pointers.

The contents of pointer variables may be changed with mathematical statements that perform addition or subtraction. This is demonstrated in Program 10-9. The first loop increments the pointer variable, stepping it through each element of the array. The second loop decrements the pointer, stepping it through the array backwards.

### Program 10-9

```
1 // This program uses a pointer to display
2 // the contents of an array.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 const int SIZE = 8;
9 int set[] = {5, 10, 15, 20, 25, 30, 35, 40};
10 int *numPtr; // Pointer
11
12 // Make numPtr point to the set array
13 numPtr = set;
14
15 // Use the pointer to display the array elements
16 cout << "The numbers in set are:\n";
17 for (int index = 0; index < SIZE; index++)
18 {
19 cout << *numPtr << " ";
20 numPtr++;
21 }
22
23 // Display the array elements in reverse order
24 cout << "\nThe numbers in set backwards are:\n";
25 for (int index = 0; index < SIZE; index++)
26 {
27 numPtr--;
28 cout << *numPtr << " ";
29 }
30 return 0;
31 }
```

### Program Output

The numbers in set are:
5 10 15 20 25 30 35 40
The numbers in set backwards are:
40 35 30 25 20 15 10 5

> NOTE: Because numPtr is a pointer, the increment operator adds the size of one integer to numPtr, so it points to the next element in the array. Likewise, the decrement operator subtracts the size of one integer from the pointer.

Not all arithmetic operations may be performed on pointers. For example, you cannot use multiplication or division with pointers. The following operations are allowable:

- The ++ and -- operators may be used to increment or decrement a pointer variable.
- An integer may be added to or subtracted from a pointer variable. This may be performed with the + and - operators, or the += and -= operators.
- A pointer may be subtracted from another pointer.

## 10.5 Initializing Pointers

CONCEPT: Pointers may be initialized with the address of an existing object.

Remember that a pointer is designed to point to an object of a specific data type. When a pointer is initialized with an address, it must be the address of an object the pointer can point to. For instance, the following definition of pint is legal because myValue is an integer:

```
int myValue;
int *pint = &myValue;
```

The following is also legal because ages is an array of integers:

```
int ages[20];
int *pint = ages;
```

But the following definition of pint is illegal because myFloat is not an int:

```
float myFloat;
int *pint = &myFloat; // Illegal!
```
