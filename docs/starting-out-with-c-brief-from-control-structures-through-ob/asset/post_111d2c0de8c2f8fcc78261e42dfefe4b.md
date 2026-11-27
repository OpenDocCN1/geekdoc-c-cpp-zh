
## Program 7-10

```cpp
// This program stores, in an array, the hours worked by
// employees who all make the same hourly wage.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const int NUM_EMPLOYEES = 5;
   int hours[NUM_EMPLOYEES];
   double payrate;

   // Input the hours worked.
   cout << "Enter the hours worked by ";
   cout << NUM_EMPLOYEES << " employees who all\n";
   cout << "earn the same hourly rate.\n";
   for (int index = 0; index < NUM_EMPLOYEES; index++)
   {
      cout << "Employee #" << (index + 1) << ": ";
      cin >> hours[index];
   }

   // Input the hourly rate for all employees.
   cout << "Enter the hourly pay rate for all the employees: ";
   cin >> payrate;

   // Display each employee's gross pay.
   cout << "Here is the gross pay for each employee:\n";
   cout << fixed << showpoint << setprecision(2);
   for (int index = 0; index < NUM_EMPLOYEES; index++)
   {
      double grossPay = hours[index] * payrate;
      cout << "Employee #" << (index + 1);
      cout << ": $" << grossPay << endl;
   }
   return 0;
}
```

## Program Output with Example Input Shown in Bold

Enter the hours worked by 5 employees
earn the same hourly rate.
Employee #1: 5 [Enter]
Employee #2: 10 [Enter]
Employee #3: 15 [Enter]
Employee #4: 20 [Enter]
Employee #5: 40 [Enter]
Enter the hourly pay rate for all the employees: 12.75 [Enter]
Here is the gross pay for each employee:
Employee #1: $63.75
Employee #2: $127.50
Employee #3: $191.25
Employee #4: $255.00
Employee #5: $510.00

The following statement in line 32 defines the variable grossPay and initializes it with the value of hours[index] times payRate:

```cpp
double grossPay = hours[index] * payRate;
```

Array elements may also be used in relational expressions. For example, the following if statement tests cost[20] to determine whether it is less than cost[0]:

```cpp
if (cost[20] < cost[0])
```

And the following statement sets up a while loop to iterate as long as value[place] does not equal 0:

```cpp
while (value[place] != 0)
```

## Thou Shalt Not Assign

The following code defines two integer arrays: newValues and oldValues. newValues is uninitialized and oldValues is initialized with 10, 100, 200, and 300:

```cpp
const int SIZE = 4;
int oldValues[SIZE] = {10, 100, 200, 300};
int newValues[SIZE];
```

At first glance, it might appear that the following statement assigns the contents of the oldValues array to newValues:

```cpp
newValues = oldValues;    // Wrong!
```

Unfortunately, this statement will not work. The only way to assign one array to another is to assign the individual elements in the arrays. Usually, this is best done with a loop, such as:

```cpp
for (int count = 0; count < SIZE; count++)
    newValues[count] = oldValues[count];
```

The reason the assignment operator will not work with an entire array at once is complex, but important to understand. Anytime the name of an array is used without brackets and a subscript, it is seen as the array's beginning memory address. To illustrate this, consider the definition of the arrays newValues and oldValues above. Figure 7-13 depicts the two arrays in memory.

## Figure 7-13

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_417_0.png)

In the figure, newValues is shown starting at memory address 8012 and oldValues is shown starting at 8024. (Of course, these are just arbitrary addresses, picked for illustration purposes. In reality the addresses would probably be different.) Table 7-2 shows various expressions that use the names of these arrays, and their values.

| Expression | Value |
|---|---|
| oldValues[0] | 10 (Contents of Element 0 of oldValues) |
| oldValues[1] | 100 (Contents of Element 1 of oldValues) |
| oldValues[2] | 200 (Contents of Element 2 of oldValues) |
| oldValues[3] | 300 (Contents of Element 3 of oldValues) |
| newValues | 8012 (Memory Address of newValues) |
| oldValues | 8024 (Memory Address of oldValues) |

Because the name of an array without the brackets and subscript stands for the array's starting memory address, the following statement

```cpp
newValues = oldValues;
```

is interpreted by C++ as

```cpp
8012 = 8024;
```

The statement will not work because you cannot change the starting memory address of an array.

## Printing the Contents of an Array

Suppose we have the following array definition:

```cpp
const int SIZE = 5;
int array[SIZE] = {10, 20, 30, 40, 50};
```

You now know that an array's name is seen as the array's beginning memory address. This explains why the following statement cannot be used to display the contents of array:

```cpp
cout << array << endl; //Wrong!
```

When this statement executes, cout will display the array's memory address, not the array's contents. You must use a loop to display the contents of each of the array's elements, as follows.

```cpp
for (int count = 0; count < SIZE; count++)
    cout << array[count] << endl;
```

The only exception to this rule is when you are displaying the contents of a char array that contains a C-string. For example, assume a program has the following code segment:

```cpp
char name[] = "Ruth";
cout << name << endl;
```

This cout statement displays the string "Ruth" instead of the array's address. This is because the stream insertion operator is designed to behave differently when it receives the address of a char array. When the stream insertion operator receives the address of a char array, it assumes a C-string is stored at that address, and sends the C-string to cout.

**WARNING!** Do not pass the name of a char array to cout if the char array does not contain a null-terminated C-string. If you do, cout will display all the characters in memory, starting at the array's address, until it encounters a null terminator.

## Summing the Values in a Numeric Array

To sum the values in an array, you must use a loop with an accumulator variable. The loop adds the value in each array element to the accumulator. For example, assume that the following statements appear in a program and that values have been stored in the units array.

```cpp
const int NUM_UNITS = 24;
int units[NUM_UNITS];
```

The following loop adds the values of each element in the array to the total variable. When the code is finished, total will contain the sum of the units array's elements.

```cpp
int total = 0; // Initialize accumulator
for (int count = 0; count < NUM_UNITS; count++)
    total += units[count];
```

**NOTE:** The first statement in the code segment sets total to 0. Recall from Chapter 5 that an accumulator variable must be set to 0 before it is used to keep a running total or sum will not be correct.

## Getting the Average of the Values in a Numeric Array

The first step in calculating the average of all the values in an array is to sum the values. The second step is to divide the sum by the number of elements in the array. Assume that the following statements appear in a program and that values have been stored in the scores array.

```cpp
const int NUM_SCORES = 10;
double scores[NUM_SCORES];
```

The following code calculates the average of the values in the scores array. When the code completes, the average will be stored in the average variable.

```cpp
double total = 0; // Initialize accumulator
double average; // Will hold the average
for (int count = 0; count < NUM_SCORES; count++)
    total += scores[count];
average = total / NUM_SCORES;
```

Notice that the last statement, which divides total by numScores, is not inside the loop. This statement should only execute once, after the loop has finished its iterations.

## Finding the Highest and Lowest Values in a Numeric Array

The algorithms for finding the highest and lowest values in an array are very similar. First, let's look at code for finding the highest value in an array. Assume that the following code exists in a program, and that values have been stored in the array.

```cpp
const int SIZE = 50;
int numbers[SIZE];
```

The code to find the highest value in the array is as follows.

```cpp
int count;
int highest;

highest = numbers[0];
for (count = 1; count < SIZE; count++)
{
    if (numbers[count] > highest)
        highest = numbers[count];
}
```

First we copy the value in the first array element to the variable highest. Then the loop compares all of the remaining array elements, beginning at subscript 1, to the value in highest. Each time it finds a value in the array that is greater than highest, it copies that value to highest. When the loop has finished, highest will contain the highest value in the array.

The following code finds the lowest value in the array. As you can see, it is nearly identical to the code for finding the highest value.

```cpp
int count;
int lowest;

lowest = numbers[0];
for (count = 1; count < SIZE; count++)
{
    if (numbers[count] < lowest)
        lowest = numbers[count];
}
```

When the loop has finished, lowest will contain the lowest value in the array.

## Partially Filled Arrays

Sometimes you need to store a series of items in an array, but you do not know the number of items that there are. As a result, you do not know the exact number of elements needed for the array. One solution is to make the array large enough to hold the largest possible number of items. This can lead to another problem, however. If the actual number of items stored in the array is less than the number of elements, the array will be only partially filled. When you process a partially filled array, you must only process the elements that contain valid data items.
