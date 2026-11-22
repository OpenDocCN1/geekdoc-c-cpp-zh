
```cpp
// Read the numbers from the file into the array.
while (count < ARRAY_SIZE && inputFile >> numbers[count])
    count++;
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

The while loop in lines 17 and 18 reads items from the file and assigns them to elements of the numbers array. Notice that the loop tests two Boolean expressions, connected by the && operator:

- The first expression is count < ARRAY_SIZE. The purpose of this expression is to prevent the loop from writing beyond the end of the array. If the expression is true, the second Boolean expression is tested. If this expression is false, however, the loop stops.
- The second expression is inputFile >> numbers[count]. This expression reads a value from the file and stores it in the numbers[count] array element. If a value is successfully read from the file, the expression is true and the loop continues. If no value can be read from the file, however, the expression is false and the loop stops.

Each time the loop iterates, it increments count in line 18.

## Writing the Contents of an Array to a File

Writing the contents of an array to a file is also a straightforward matter. Use a loop to step through each element of the array, writing its contents to a file. Program 4 demonstrates.

### Program 4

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

    // Close the file.
    outputFile.close();

    // That's it!
    cout << "The numbers were saved to the file.\n ";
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

## No Bounds Checking in C++

CONCEPT: C++ does not prevent you from overwriting an array's bounds.

C++ is a popular language for software developers who have to write fast, efficient code. To increase runtime efficiency, C++ does not provide many of the common safeguards to prevent unsafe memory access found in other languages. For example, C++ does not perform array bounds checking. This means you can write programs with subscripts that go beyond the boundaries of a particular array. Program 5 demonstrates this capability.

WARNING! Think twice before you compile and run Program 5. The program will attempt to write to an area of memory outside the array. This is an invalid operation and will most likely cause the program to crash.

### Program 5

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
	cout << "has not crashed! Here are the numbers:\n";
	for (count = 0; count < 5; count++)
		cout << values[count] << endl;
	return 0;
}
```

The values array has three integer elements, with the subscripts 0, 1, and 2. The loop, however, stores the number 100 in elements 0, 1, 2, 3, and 4. The elements with subscripts 3 and 4 do not exist, but C++ allows the program to write beyond the boundary of the array, as if those elements were there. Figure 9 depicts the way the array is set up in memory when the program first starts to execute, and what happens when the loop writes data beyond the boundary of the array.

![](img/ea048bc65e8ee21d98a0fbb890f80641_391_0.png)

![](img/ea048bc65e8ee21d98a0fbb890f80641_391_1.png)

Although C++ programs are fast and efficient, the absence of safeguards such as array bounds checking usually proves to be a bad thing. It's easy for C++ programmers to make careless mistakes that allow programs to access areas of memory that are supposed to be off-limits. You must always make sure that any time you assign values to array elements, the values are written within the array's boundaries.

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

## Checkpoint

- 1 Define the following arrays:
  - A) empNums, a 100-element array of ints
  - B) payRates, a 25-element array of floats
  - C) miles, a 14-element array of longs
  - D) cityName, a 26-element array of string objects
  - E) lightYears, a 1,000-element array of doubles

- 2 What's wrong with the following array definitions?
  ```cpp
  int readings[-1];
  float measurements[4.5];
  int size;
  string names[size];
  ```

- 3 What would the valid subscript values be in a four-element array of doubles?

- 4 What is the difference between an array's size declarator and a subscript?

- 5 What is "array bounds checking"? Does C++ perform it?

- 6 What is the output of the following code?
  ```cpp
  int values[5], count;
  for (count = 0; count < 5; count++)
  values[count] = count + 1;
  for (count = 0; count < 5; count++)
  cout << values[count] << endl;
  ```

- 7 The following program skeleton contains a 20-element array of ints called fish. When completed, the program should ask how many fish were caught by fishermen 1 through 20, and store this data in the array. Complete the program.
  ```cpp
  #include <iostream>
  using namespace std;
  int main()
  {
  const int NUM_FISH = 20;
  int fish[NUM_FISH];
  // You must finish this program. It should ask how
  // many fish were caught by fishermen 1-20, and
  // store this data in the array fish.
  return 0;
  }
  ```

## Array Initialization

CONCEPT: Arrays may be initialized when they are defined.

Like regular variables, C++ allows you to initialize an array's elements when you create the array. Here is an example:

```cpp
const int MONTHS = 12;
int days[MONTHS] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
```

## Arrays

The series of values inside the braces and separated with commas is called an _initialization list_. These values are stored in the array elements in the order they appear in the list. (The first value, 31, is stored in days[0], the second value, 28, is stored in days[1], and so forth.) Figure 10 shows the contents of the array after the initialization.

### Figure 10

| Subscripts | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | 31 | 28 | 31 | 30 | 31 | 30 | 31 | 31 | 30 | 31 | 30 | 31 |

Program 6 demonstrates how an array may be initialized.

```cpp
// This program displays the number of days in each month.
#include <iostream>
using namespace std;

int main()
{
   const int MONTHS = 12;
   int days[MONTHS] = { 31, 28, 31, 30,
                        31, 30, 31, 31,
                        30, 31, 30, 31};

   for (int count = 0; count < MONTHS; count++)
   {
      cout << "Month " << (count + 1) << " has ";
      cout << days[count] << " days.\n";
   }
   return 0;
}
```

### Program Output

Month 1 has 31 days.
Month 2 has 28 days.
Month 3 has 31 days.
Month 4 has 30 days.
Month 5 has 31 days.
Month 6 has 30 days.
Month 7 has 31 days.
Month 8 has 31 days.
Month 9 has 30 days.
Month 10 has 31 days.
Month 11 has 30 days.
Month 12 has 31 days.
