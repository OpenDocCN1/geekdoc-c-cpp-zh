
A partially filled array is normally used with an accompanying integer variable that holds the number of items stored in the array. For example, suppose a program uses the following code to create an array with 100 elements, and an int variable named count that will hold the number of items stored in the array:

```
const int SIZE = 100;
int array[SIZE];
int count = 0;
```

Each time we add an item to the array, we must increment count. The following code demonstrates.

```
int number;
cout << "Enter a number or -1 to quit: ";
cin >> number;
while (number != -1 && count < SIZE)
{
    count++;
    array[count - 1] = number;
    cout << "Enter a number or -1 to quit: ";
    cin >> number;
}
```

Each iteration of this sentinel-controlled loop allows the user to enter a number to be stored in the array, or -1 to quit. The count variable is incremented, and then used to calculate the subscript of the next available element in the array. When the user enters -1, or count exceeds 99, the loop stops. The following code displays all of the valid items in the array.

```
for (int index = 0; index < count; index++)
{
    cout << array[index] << endl;
}
```

Notice that this code uses count to determine the maximum array subscript to use.

Program 7-11 shows how this technique can be used to read an unknown number of items from a file into an array. The program reads values from the file numbers.txt, which is located on the Student CD.

### Program 7-11

```
// This program reads data from a file into an array.
#include <iostream>
#include <fstream>
using namespace std;
int main()
{
    const int ARRAY_SIZE = 100; // Array size
    int numbers[ARRAY_SIZE]; // Array with 100 elements
    int count = 0; // Loop counter variable
    ifstream inputFile; // Input file stream object
    inputFile.open("numbers.txt"); // Open the file.

    // Read the numbers from the file into the array.
    // After this loop executes, the count variable will hold
    // the number of values that were stored in the array.
    while (count < ARRAY_SIZE && inputFile >> numbers[count])
    count++;

    // Close the file.
    inputFile.close();

    // Display the numbers read.
    cout << "The numbers are: ";
    for (int index = 0; index < count; index++)
    cout << numbers[index] << " ";

    cout << endl;
    return 0;
}
```

### Program Output

```
The numbers are: 47 89 65 36 12 25 17 8 62 10 87 62
```

Look closer at the while loop that begins in line 18. It repeats as long as count is less than ARRAY_SIZE and the end of the file has not been encountered. The first part of the while loop’s test expression, count < ARRAY_SIZE, prevents the loop from writing outside the array boundaries. Recall from Chapter 4 that the && operator performs short-circuit evaluation, so the second part of the while loop’s test expression, inputFile >> values[count], will be executed only if count is less than ARRAY_SIZE.

## Comparing Arrays

We have already noted that you cannot simply assign one array to another array. You must assign each element of the first array to an element of the second array. In addition, you cannot use the == operator with the names of two arrays to determine whether the arrays are equal. For example, the following code appears to compare two arrays, but in reality does not.

```
int firstArray[] = { 5, 10, 15, 20, 25 };
int secondArray[] = { 5, 10, 15, 20, 25 };
if (firstArray == secondArray) // This is a mistake.
cout << "The arrays are the same.\n";
else
cout << "The arrays are not the same.\n";
```

When you use the == operator with array names, the operator compares the beginning memory addresses of the arrays, not the contents of the arrays. The two array names in this code will obviously have different memory addresses. Therefore, the result of the expression firstArray == secondArray is false and the code reports that the arrays are not the same.

To compare the contents of two arrays, you must compare the elements of the two arrays. For example, look at the following code.

```
const int SIZE = 5;
int firstArray[SIZE] = { 5, 10, 15, 20, 25 };
int secondArray[SIZE] = { 5, 10, 15, 20, 25 };
bool arraysEqual = true; // Flag variable
int count = 0; // Loop counter variable

// Determine whether the elements contain the same data.
while (arraysEqual && count < SIZE)
{
    if (firstArray[count] != secondArray[count])
    arraysEqual = false;
    count++;
}

if (arraysEqual)
cout << "The arrays are equal.\n";
else
cout << "The arrays are not equal.\n";
```

This code determines whether firstArray and secondArray contain the same values. A bool variable, arraysEqual, which is initialized to true, is used to signal whether the arrays are equal. Another variable, count, which is initialized to 0, is used as a loop counter variable.

Then a while loop begins. The loop executes as long as arraysEqual is true and the counter variable count is less than SIZE. During each iteration, it compares a different set of corresponding elements in the arrays. When it finds two corresponding elements that have different values, the arraysEqual variable is set to false. After the loop finishes, an if statement examines the arraysEqual variable. If the variable is true, then the arrays are equal and a message indicating so is displayed. Otherwise, they are not equal, so a different message is displayed. This code can be found in the program ArrayCompare.cpp on the Student CD.

## 7.6 Focus on Software Engineering: Using Parallel Arrays

CONCEPT: By using the same subscript, you can build relationships between data stored in two or more arrays.

Sometimes it's useful to store related data in two or more arrays. It's especially useful when the related data is of unlike types. For example, Program 7-12 is another variation of the payroll program. It uses two arrays: one to store the hours worked by each employee (as ints), and another to store each employee's hourly pay rate (as doubles).

### Program 7-12

```
// This program uses two parallel arrays: one for hours
// worked and one for pay rate.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const int NUM_EMPLOYEES = 5; // Number of employees
   int hours[NUM_EMPLOYEES]; // Holds hours worked
   double payRate[NUM_EMPLOYEES]; // Holds pay rates

   // Input the hours worked and the hourly pay rate.
   cout << "Enter the hours worked and the hourly pay rate " <<
      " of " << NUM_EMPLOYEES << " employees.\n";
   for (int index = 0; index < NUM_EMPLOYEES; index++)
   {
      cout << "Hours worked by employee #" << (index+1) << ": ";
      cin >> hours[index];
      cout << "Hourly pay rate for employee #" << (index+1) << ": ";
      cin >> payRate[index];
   }

   // Display each employee's gross pay.
   cout << "\nHere is the gross pay for each employee:\n";
   cout << fixed << showpoint << setprecision(2);
   for (int index = 0; index < NUM_EMPLOYEES; index++)
   {
      double grossPay = hours[index] * payRate[index];
      cout << "Employee #" << (index + 1)
           << ": $" << grossPay << endl;
   }
   return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter the hours worked by 5 employees and their
hourly pay rates.
Hours worked by employee #1: **10 [Enter]**
Hourly pay rate for employee #1: **9.75 [Enter]**
Hours worked by employee #2: **15 [Enter]**
Hourly pay rate for employee #2: **8.62 [Enter]**
Hours worked by employee #3: **20 [Enter]**
Hourly pay rate for employee #3: **10.50 [Enter]**
Hours worked by employee #4: **40 [Enter]**
Hourly pay rate for employee #4: **18.75 [Enter]**
Hours worked by employee #5: **40 [Enter]**
Hourly pay rate for employee #5: **15.65 [Enter]**
(program output continues)

### Program 7-12 (continued)

```
Here is the gross pay for each employee:
Employee #1: $97.50
Employee #2: $129.30
Employee #3: $210.00
Employee #4: $750.00
Employee #5: $626.00
```

Notice in the loops that the same subscript is used to access both arrays. That's because the data for one employee is stored in the same relative position in each array. For example, the hours worked by employee #1 are stored in hours[0], and the same employee's pay rate is stored in payRate[0]. The subscript relates the data in both arrays.

This concept is illustrated in Figure 7-14.

### Figure 7-14

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_425_0.png)

### Checkpoint

- 7.8 Define the following arrays:
  - A) ages, a 10-element array of ints initialized with the values 5, 7, 9, 14, 15, 17, 18, 19, 21, and 23.
  - B) temps, a 7-element array of floats initialized with the values 14.7, 16.3, 18.43, 21.09, 17.9, 18.76, and 26.7.
  - C) alpha, an 8-element array of chars initialized with the values 'J', 'B', 'L', 'A', '^', '$', 'H', and 'M'.

- 7.9 Is each of the following a valid or invalid array definition? (If a definition is invalid, explain why.)

```
int numbers[10] = {0, 0, 1, 0, 0, 0, 1, 0, 0, 1};
int matrix[5] = {1, 2, 3, 4, 5, 6, 7};
double radi[10] = {3.2, 4.7};
int table[7] = {2, ., 27., 45, 39};
char codes[ ] = {'A', 'X', '1', '2', 's'};
int blanks[ ];
char name[6] = "Joanne";
```
