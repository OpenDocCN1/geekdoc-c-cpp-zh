
## 10.3 The Relationship Between Arrays and Pointers

### Program 10-4

```cpp
// This program demonstrates the ability of a pointer to
// point to different variables.
#include <iostream>
using namespace std;

int main()
{
   int x = 25, y = 50, z = 75;   // Three int variables
   int *ptr;                     // Pointer variable

   // Display the contents of x, y, and z
   cout << "Here are the values of x, y, and z.\n";
   cout << x << " " << y << " " << z << endl;

   // Use the pointer to manipulate x, y, and z
   ptr = &x;                     // Store the address of x in ptr
   *ptr *= 2;                    // Multiply value in x by 2

   ptr = &y;                     // Store the address of y in ptr
   *ptr *= 2;                    // Multiply value in y by 2

   ptr = &z;                     // Store the address of z in ptr
   *ptr *= 2;                    // Multiply value in z by 2

   // Display the contents of x, y, and z
   cout << "Once again, here are the values "
        << "of x, y, and z.\n";
   cout << x << " " << y << " " << z << endl;
   return 0;
}
```

### Program Output

Here are the values of x, y, and z:
25 50 75
Once again, here are the values of x, y, and z:
50 100 150

> **NOTE:** So far you've seen three different uses of the asterisk in C++:
> 
> - As the multiplication operator, in statements such as
>   `distance = speed * time;`
> 
> - In the definition of a pointer variable, such as
>   `int *ptr;`
> 
> - As the indirection operator, in statements such as
>   `*ptr = 100;`

CONCEPT: Array names can be used as pointer constants, and pointers can be used as array names.

You learned earlier that an array name, without brackets and a subscript, actually represents the starting address of the array. This means that an array name is really a pointer. Program 10-5 illustrates this by showing an array name being used with the indirection operator.

### Program 10-5

```cpp
// This program shows an array name being dereferenced with the *
// operator.
#include <iostream>
using namespace std;

int main()
{
   short numbers[] = {10, 20, 30, 40, 50};

   cout << "The first element of the array is ";
   cout << *numbers << endl;
   return 0;
}
```

### Program Output

The first element of the array is 10

Because numbers works like a pointer to the starting address of the array in Program 10-5, the first element is retrieved when numbers is dereferenced. So, how could the entire contents of an array be retrieved using the indirection operator? Remember, array elements are stored together in memory, as illustrated in Figure 10-3.

### Figure 10-3

![](img/34e6087a6b084e502c9233c5b61bc3ee_669_0.png)

It makes sense that if numbers is the address of numbers[0], values could be added to numbers to get the addresses of the other elements in the array. It’s important to know, however, that pointers do not work like regular variables when used in mathematical statements. In C++, when you add a value to a pointer, you are actually adding that value times the size of the data type being referenced by the pointer. In other words, if you add one to numbers, you are actually adding 1 * sizeof(short) to numbers. If you add two to numbers, the result is numbers + 2 * sizeof(short), and so forth. On a PC, this means the following are true, because short integers typically use 2 bytes:

- *(numbers + 1) is the value at address numbers + 1 * 2
- *(numbers + 2) is the value at address numbers + 2 * 2
- *(numbers + 3) is the value at address numbers + 3 * 2

and so forth.

This automatic conversion means that an element in an array can be retrieved by using its subscript or by adding its subscript to a pointer to the array. If the expression *numbers, which is the same as *(numbers + 0), retrieves the first element in the array, then *(numbers + 1) retrieves the second element. Likewise, *(numbers + 2) retrieves the third element, and so forth. Figure 10-4 shows the equivalence of subscript notation and pointer notation.

### Figure 10-4

![](img/34e6087a6b084e502c9233c5b61bc3ee_670_0.png)

> NOTE: The parentheses are critical when adding values to pointers. The * operator has precedence over the + operator, so the expression *numbers + 1 is not equivalent to *(numbers + 1). The expression *numbers + 1 adds one to the contents of the first element of the array, while *(numbers + 1) adds one to the address in numbers, then dereferences it.

### Program 10-6

```cpp
// This program processes an array using pointer notation.
#include <iostream>
using namespace std;

int main()
{
    const int SIZE = 5;      // Size of the array
    int numbers[SIZE];       // Array of integers

    // Get values to store in the array
    // Use pointer notation instead of subscripts
    cout << "Enter " << SIZE << " numbers: ";
    for (int count = 0; count < SIZE; count++)
        cin >> *(numbers + count);

    // Display the values in the array
    // Use pointer notation instead of subscripts
    cout << "Here are the numbers you entered.\n";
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

```
array[index] is equivalent to *(array + index)
```

> WARNING! Remember that C++ performs no bounds checking with arrays. When stepping through an array with a pointer, it's possible to give the pointer an address outside of the array.

To demonstrate just how close the relationship is between array names and pointers, look at Program 10-7. It defines an array of doubles and a double pointer, which is assigned the starting address of the array. Not only is pointer notation then used with the array name, but subscript notation is used with the pointer!

### Program 10-7

```cpp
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
cout << "Here are the values in the coins array.\n";
for (int count = 0; count < NUM_COINS; count++)
cout << doublePtr[count] << " ";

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

```
Here are the values in the coins array:
0.05 0.1 0.25 0.5 1
And here they are again:
0.05 0.1 0.25 0.5 1
```

Notice that the address operator is not needed when an array’s address is assigned to a pointer. Since the name of an array is already an address, use of the & operator would be incorrect. You can, however, use the address operator to get the address of an individual element in an array. For instance, &numbers[1] gets the address of numbers[1]. This technique is used in Program 10-8.

### Program 10-8

```cpp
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

```
Here are the values in the coins array:
0.05 0.1 0.25 0.5 1
```
