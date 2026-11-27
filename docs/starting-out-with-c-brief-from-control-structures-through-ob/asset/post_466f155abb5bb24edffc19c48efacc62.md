
```cpp
6 int main()
7 {
8 const int NUM_EMPLOYEES = 6; // Number of employees
9 int hours[NUM_EMPLOYEES]; // Each employee's hours
10 int count; // Loop counter
11 
12 // Input the hours worked.
13 for (count = 0; count < NUM_EMPLOYEES; count++)
14 {
15 cout << "Enter the hours worked by employee "
16 << (count + 1) << ": ";
17 cin >> hours[count];
18 }
19 
20 // Display the contents of the array.
21 cout << "The hours you entered are:";
22 for (count = 0; count < NUM_EMPLOYEES; count++)
23 cout << " " << hours[count];
24 cout << endl;
25 return 0;
26 }
```

Program Output with Example Input Shown in Bold
Enter the hours worked by employee 1: 20 [Enter]
Enter the hours worked by employee 2: 12 [Enter]
Enter the hours worked by employee 3: 40 [Enter]
Enter the hours worked by employee 4: 30 [Enter]
Enter the hours worked by employee 5: 30 [Enter]
Enter the hours worked by employee 6: 15 [Enter]
The hours you entered are: 20 12 40 30 30 15

The first for loop, in lines 13 through 18, prompts the user for each employee's hours. Take a closer look at lines 15 through 17:

```cpp
cout << "Enter the hours worked by employee "
     << (count + 1) << ": ";
cin >> hours[count];
```

Notice that the cout statement uses the expression count + 1 to display the employee number, but the cin statement uses count as the array subscript. This is because the hours for employee number 1 are stored in hours[0], the hours for employee number 2 are stored in hours[1], and so forth.

The loop in lines 22 through 23 also uses the count variable to step through the array, displaying each element.

> NOTE: You can use any integer expression as an array subscript. For example, the first loop in Program 7-2 could have been written like this:
> ```cpp
> for (count = 1; count <= NUM_EMPLOYEES; count++)
> {
>     cout << "Enter the hours worked by employee "
>          << count << " : ";
>     cin >> hours[count - 1];
> }
> ```
> In this code the cin statement uses the expression count - 1 as a subscript.

Inputting data into an array must normally be done one element at a time. For example, the following cin statement will not input data into the hours array:

```cpp
cin >> hours; // Wrong! This will NOT work.
```

Instead, you must use multiple cin statements to read data into each array element, or use a loop to step through the array, reading data into its elements. Also, outputting an array's contents must normally be done one element at a time. For example, the following cout statement will not display the contents of the hours array:

```cpp
cout << hours; // Wrong! This will NOT work.
```

Instead, you must output each element of the array separately.

## Reading Data from a File into an Array

In many circumstances you will need to read data from a file and store it in an array. The process is straightforward, and in most cases is best done with a loop. Each iteration of the loop reads an item from the file and stores it in an array element. Program 7-3 demonstrates into an array.

### Program 7-3

```cpp
// This program reads data from a file into an array.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    const int ARRAY_SIZE = 10; // Array size
    int numbers[ARRAY_SIZE]; // Array with 10 elements
    int count; // Loop counter variable
    ifstream inputFile; // Input file stream object

    inputFile.open("TenNumbers.txt"); // Open the file.
    // Read the 10 numbers from the file into the array.
    for (count = 0; count < ARRAY_SIZE; count++)
        inputFile >> numbers[count];
    // Close the file.
    inputFile.close();
    // Display the numbers read:
    cout << "The numbers are: ";
    for (count = 0; count < ARRAY_SIZE; count++)
        cout << numbers[count] << " ";
    cout << endl;
    return 0;
}
```

### Program Output

The numbers are: 101 102 103 104 105 106 107 108 109 110

## Writing the Contents of an Array to a File

Writing the contents of an array to a file is also a straightforward matter. Use a loop to step through each element of the array, writing its contents to a file. Program 7-4 demonstrates.

### Program 7-4

```cpp
// This program writes the contents of an array to a file.
#include <iostream>
#include <fstream>
using namespace std;
int main()
{
    const int ARRAY_SIZE = 10; // Array size
    int numbers[ARRAY_SIZE]; // Array with 10 elements
    int count; // Loop counter variable
    ofstream outputFile; // Output file stream object
    // Store values in the array.
    for (count = 0; count < ARRAY_SIZE; count++)
        numbers[count] = count;
    // Open a file for output.
    outputFile.open("SavedNumbers.txt");
    // Write the array contents to the file.
    for (count = 0; count < ARRAY_SIZE; count++)
        outputFile << numbers[count] << endl;
    // (program continues)
    // Close the file.
    outputFile.close();

    // That's it!
    cout << "The numbers were saved to the file.\n";
    return 0;
}
```

### Program Output

The numbers were saved to the file.

### Contents of the File SavedNumbers.txt

- 0
- 1
- 2
- 3
- 4
- 5
- 6
- 7
- 8
- 9

## 7.3 No Bounds Checking in C++

> CONCEPT: C++ gives you the freedom to store data past an array's boundaries.

Historically, one of the reasons for C++'s popularity has been the freedom it gives programmers to work with the computer's memory. Many of the safeguards provided by other languages to prevent programs from unsafely accessing memory are absent in C++. For example, C++ does not perform array bounds checking. This means you can write programs with subscripts that go beyond the boundaries of a particular array. Program 7-5 demonstrates this capability.

> WARNING! Think twice before you compile and run Program 7-5. The program will attempt to write to an area of memory outside the array. This is an invalid operation, and will most likely cause the program to crash.

### Program 7-5

```cpp
// This program unsafely accesses an area of memory by writing
// values beyond an array's boundary.
// WARNING: If you compile and run this program, it could crash.
#include <iostream>
using namespace std;

int main()
{
   const int SIZE = 3; // Constant for the array size
   int values[SIZE]; // An array of 3 integers
   int count; // Loop counter variable

   // Attempt to store five numbers in the three-element array.
   cout << "I will store 5 numbers in a 3-element array!\n";
   for (count = 0; count < 5; count++)
      values[count] = 100;

   // If the program is still running, display the numbers.
   cout << "If you see this message, it means the program\n";
   cout << "has not crashed! Here are the numbers.\n";
   for (count = 0; count < 5; count++)
      cout << values[count] << endl;

   return 0;
}
```

The values array has three integer elements, with the subscripts 0, 1, and 2. The loop, however, stores the number 100 in elements 0, 1, 2, 3, and 4. The elements with subscripts 3 and 4 do not exist, but C++ allows the program to write beyond the boundary of the array, as if those elements were there. Figure 7-9 depicts the way the array is set up in memory when the program first starts to execute, and what happens when the loop writes data beyond the boundary of the array.

### Figure 7-9

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_408_0.png)

Although C++ provides the programmer a great deal of power and freedom, the absence of safeguards such as array bounds checking usually proves to be a bad thing. It's easy for C++ programmers to make careless mistakes that allow programs to access areas of memory that are supposed to be off-limits. You must always make sure that any time you assign values to array elements, the values are written within the array's boundaries.

## Watch for Off-by-One Errors

In working with arrays, a common type of mistake is the off-by-one error. This is an easy mistake to make because array subscripts start at 0 rather than 1. For example, look at the following code:

```cpp
// This code has an off-by-one error.
const int SIZE = 100;
int numbers[SIZE];
for (int count = 1; count <= SIZE; count++)
   numbers[count] = 0;
```

The intent of this code is to create an array of integers with 100 elements, and store the value 0 in each element. However, this code has an off-by-one error. The loop uses its counter variable, count, as a subscript with the numbers array. During the loop's execution, the variable count takes on the values 1 through 100, when it should take on the values 0 through 99. As a result, the first element, which is at subscript 0, is skipped. In addition, the loop attempts to use 100 as a subscript during the last iteration. Because 100 is an invalid subscript, the program will write data beyond the array's boundaries.

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_409_0.png)

## Checkpoint

- 7.1 Define the following arrays:
  - A) empNums, a 100-element array of ints
  - B) payRates, a 25-element array of floats
  - C) miles, a 14-element array of longs
  - D) cityName, a 26-element array of chars
  - E) lightYears, a 1,000-element array of doubles

- 7.2 What's wrong with the following array definitions?

```cpp
int readings[-1];
float measurements[4.5];
int size;
char name[size];
```

- 7.3 What would the valid subscript values be in a four-element array of doubles?

- 7.4 What is the difference between an array's size declarator and a subscript?

- 7.5 What is “array bounds checking”? Does C++ perform it?

- 7.6 What is the output of the following code?

```cpp
int values[5], count;
for (count = 0; count < 5; count++)
   values[count] = count + 1;
for (count = 0; count < 5; count++)
   cout << values[count] << endl;
```
