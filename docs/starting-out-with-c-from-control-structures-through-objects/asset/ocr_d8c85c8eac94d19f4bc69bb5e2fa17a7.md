Then a while loop begins. The loop executes as long as arraysEqual is true and the counter variable count is less than SIZE. During each iteration, it compares a different set of corresponding elements in the arrays. When it finds two corresponding elements that have different values, the arraysEqual variable is set to false. After the loop finishes, an if statement examines the arraysEqual variable. If the variable is true, then the arrays are equal and a message indicating so is displayed. Otherwise, they are not equal, so a different message is displayed.

# 7.6 Focus on Software Engineering: Using Parallel Arrays

CONCEPT: By using the same subscript, you can build relationships between data stored in two or more arrays.

Sometimes it's useful to store related data in two or more arrays. It's especially useful when the related data is of unlike types. For example, Program 7-12 is another variation of the payroll program. It uses two arrays: one to store the hours worked by each employee (as ints), and another to store each employee's hourly pay rate (as doubles).

```
Program 7-12

1 // This program uses two parallel arrays: one for hours
2 // worked and one for pay rate.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 int main()
8 {
9     const int NUM_EMPLOYEES = 5; // Number of employees
10    int hours[NUM_EMPLOYEES]; // Holds hours worked
11    double payRate[NUM_EMPLOYEES]; // Holds pay rates
12
13    // Input the hours worked and the hourly pay rate.
14    cout << "Enter the hours worked and the hourly pay rate " << NUM_EMPLOYEES
15    << " employees and their.\n";
16    cout << "Hourly pay rates.\n";
17    for (int index = 0; index < NUM_EMPLOYEES; index++)
18    {
19        cout << "Hours worked by employee #" << (index+1) << ": ";
20        cin >> hours[index];
21        cout << "Hourly pay rate for employee #" << (index+1) << ": ";
22        cin >> payRate[index];
23    }
24
25    // Display each employee's gross pay.
```