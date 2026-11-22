# Arrays

To compare the contents of two arrays, you must compare the elements of the two arrays. For example, look at the following code.

```
const int SIZE = 5;
int firstArray[SIZE] = { 5, 10, 15, 20, 25 };
int secondArray[SIZE] = { 5, 10, 15, 20, 25 };
bool arraysEqual = true; // Flag variable
int count = 0; // Loop counter variable

// Determine whether the elements contain the same data.
// while (arraysEqual && count < SIZE)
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

Then a while loop begins. The loop executes as long as arraysEqual is true and the counter variable count is less than SIZE. During each iteration, it compares a different set of corresponding elements in the arrays. When it finds two corresponding elements that have different values, the arraysEqual variable is set to false. After the loop finishes, an if statement examines the arraysEqual variable. If the variable is true, then the arrays are equal and a message indicating so is displayed. Otherwise, they are not equal, so a different message is displayed.

# Focus on Software Engineering: Using Parallel Arrays

CONCEPT: By using the same subscript, you can build relationships between data stored in two or more arrays.

Sometimes it's useful to store related data in two or more arrays. It's especially useful when the related data is of unlike types. For example, Program 15 is another variation of the payroll program. It uses two arrays: one to store the hours worked by each employee (as ints), and another to store each employee's hourly pay rate (as doubles).

# Program 15

```
1 // This program uses two parallel arrays: one for hours
2 // worked and one for pay rate.
3 #include <iostream>
```