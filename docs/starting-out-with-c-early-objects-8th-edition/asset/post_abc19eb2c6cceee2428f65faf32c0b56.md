
## Program 8-17

```cpp
// This program uses a function to double the value of
// each element of an array.
#include <iostream>
using namespace std;

// Declare arrayType to be an alias for an array of ints
typedef int arrayType[];

// Function prototypes
void doubleArray(arrayType, int);
void showValues (arrayType, int);

int main()
{
   const int ARRAY_SIZE = 7;
   arrayType set = {1, 2, 3, 4, 5, 6, 7};

   // Display the original values
   cout << "The array's values are:\n";
   showValues(set, ARRAY_SIZE);

   // Double the values in the array
   doubleArray(set, ARRAY_SIZE);

   // Display the new values
   cout << "\nAfter calling doubleArray, the values are:\n";
   showValues(set, ARRAY_SIZE);
   cout << endl;
   return 0;
}

/********************************************************************
 *                                                                  *
 *   doubleArray                                                    *
 *   This function doubles the value of each element                *
 *   in the array whose address is passed to it.                    *
 ********************************************************************/
void doubleArray(arrayType nums, int size)
{
   for (int index = 0; index < size; index++)
      nums[index] *= 2;
}

/********************************************************************
 *                                                                  *
 *   showValues                                                     *
 *   This function displays the contents of an int array            *
 *   when passed the array's address and size as arguments.         *
 ********************************************************************/
void showValues (arrayType nums, int size)
{
   for (int index = 0; index < size; index++)
      cout << nums[index] << "  ";
   cout << endl;
}
```

## Program 8-17 (continued)

```
Program Output
The array values are:
1 2 3 4 5 6 7

After calling doubleArray, the values are:
2 4 6 8 10 12 14
```

Notice that in line 16 of Program 8-17 the set array is defined to be type arrayType rather than int set[] or int set[ARRAY_SIZE], although it could be defined either of these ways also. As in Program 8-16, it is not necessary to indicate the size of the array because it is initialized with an initialization list at the time it is created.

Notice also that in the typedef statement in line 7, the showValues prototype in line 11, and the showValues function header in line 48, there is no &. Remember, when you pass an array to a function you do not use an &.

> **NOTE:** In C++ when a regular variable is passed to a function and an & precedes its name, it means that the function is receiving a reference to the memory address where a variable is stored. An array name, however, is already a memory address. That is, instead of holding a value, it holds the starting address of where the array is located in memory. Therefore, an & should *not* be used with it.

## Using const Array Parameters

Sometimes you want a function to be able to modify the contents of an array that is passed to it as an argument, but other times you don't. In Program 8-17, for example, we needed the doubleArray function to be able to change the values in the array, but we did not want the showValues function to change them. You can prevent a function that should not change an array passed to it from accidentally making changes to it by using the const keyword. Here is what the showValues prototype and function header would look like with a const array parameter:

```
void showValues(const arrayType, int) // Function prototype
void showValues(const arrayType nums, int size) // Function header
```

Nothing in the call to the function or in the function code changes when you use a const array parameter. Only the function prototype and header are affected. When an array parameter is declared as const, the function is not allowed to make changes to the array's contents. If a statement in the function attempts to modify the array, an error will occur at compile time. As a precaution, it is a good idea to always use a const array parameter in any function that is not intended to modify its array argument.

## Some Useful Array Functions

Section 8.5 introduced you to algorithms such as summing an array and finding the highest and lowest values in an array. Now we can write general-purpose functions that perform these operations. Program 8-18, which is a modification of Program 8-10, uses the functions sumArray, getHighest, and getLowest. Because none of these functions should make changes to the array, they all have const array parameters.

```cpp
Program 8-18
// This program passes an array filled with sales data
// to functions which find and return its total, highest,
// and lowest values. The functions should not change the
// array, so they each use a const array parameter.
#include <iostream>
#include <iomanip>
using namespace std;
// Function prototypes
double sumArray (const double[], int);
double getHighest(const double[], int);
double getLowest (const double[], int);
int main()
{
    const int NUM_DAYS = 5; // Number of days
    double sales[NUM_DAYS], // Holds the daily sales amounts
           total, // Holds the week's total sales
           average, // Holds the average daily sales
           highest, // Holds the highest daily sales
           lowest; // Holds the lowest daily sales
    // Get the sales data
    cout << "Enter the sales for this week.\n";
    for (int day = 0; day < NUM_DAYS; day++)
    { cout << "Day " << (day+1) << ": ";
      cin >> sales[day];
    }
    // Get total sales and compute average sales
    total = sumArray(sales, NUM_DAYS);
    average = total / NUM_DAYS;
    // Get highest and lowest sales amounts
    highest = getHighest(sales, NUM_DAYS);
    lowest = getLowest(sales, NUM_DAYS);
    // Display results
    cout << fixed << showpoint << setprecision(2) << endl;
    cout << "The total sales are $"
         << setw(9) << total << endl;
    cout << "The average sales amount is $"
         << setw(9) << average << endl;
```

## Program 8-18 (continued)

```
cout << "The highest sales amount is $"
    << setw(9) << highest << endl;
cout << "The lowest sales amount is $"
    << setw(9) << lowest << endl;
return 0;
}
/*****************************************************************
 * sumArray
 * This function computes and returns the sum of the 
 * values in the array whose address is passed to it. *
*****************************************************************/
double sumArray(const double array[], int size)
{
    double total = 0.0; // Accumulator

    for (int count = 0; count < size; count++)
        total += array[count];
    return total;
}
/*****************************************************************
 * getHighest
 * This function finds and returns the largest value *
 * in the array whose address is passed to it. *
*****************************************************************/
double getHighest(const double array[], int size)
{
    double highest = array[0];

    for (int count = 1; count < size; count++)
    { if (array[count] > highest)
        highest = array[count];
    }
    return highest;
}
/*****************************************************************
 * getLowest
 * This function finds and returns the smallest value *
 * in the array whose address is passed to it. *
*****************************************************************/
double getLowest(const double array[], int size)
{
    double lowest = array[0];

    for (int count = 1; count < size; count++)
    { if (array[count] < lowest)
        lowest = array[count];
    }
    return lowest;
}
```

## Program 8-18 (continued)

```
Program Output with Example Input Shown in Bold
Enter the sales for this week.
Day 1: 2698.72[Enter]
Day 2: 3757.29[Enter]
Day 3: 1109.67[Enter]
Day 4: 2498.65[Enter]
Day 5: 1489.87[Enter]
The total sales are $ 11554.20
The average sales amount is $ 2310.84
The highest sales amount is $ 3757.29
The lowest sales amount is $ 1109.67
```

## Checkpoint

- 8.15 Write a typedef statement that makes the name TenInts an alias for an array that holds 10 integers.

- 8.16 When an array name is passed to a function, what is actually being passed?

- 8.17 What is the output of the following program? (You may need to consult the ASCII table in Appendix A.)

```cpp
#include <iostream>
using namespace std;
// Function prototypes
void fillArray(char [], int);
void showArray(const char [], int);
int main ()
{ char prodCode[8] = {'0', '0', '0', '0', '0', '0', '0', '0'};
    fillArray(prodCode,8);
    showArray(prodCode,8);
    return 0;
}
// Definition of function fillArray
// (Hint: 65 is the ASCII code for 'A'.)
void fillArray(char arr[], int size)
{ char code = 65;
    for (int k = 0; k < size; code++, k++)
        arr[k] = code;
}
// Definition of function showArray
void showArray(const char codes[], int size)
{ for (int k = 0; k < size; k++)
    cout << codes[k];
}
```
