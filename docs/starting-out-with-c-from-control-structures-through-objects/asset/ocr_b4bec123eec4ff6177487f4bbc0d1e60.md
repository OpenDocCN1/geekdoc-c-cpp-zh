If you pass an argument whose type is not the same as the parameter's type, the argument will be promoted or demoted automatically. For instance, the argument in the following function call would be truncated, causing the value 4 to be passed to num

```
displayValue(4.7);
```

Often, it's useful to pass several arguments into a function. Program 6-8 shows the definition of a function with three parameters.

# Program 6-8

```
// This program demonstrates a function with three parameters.
#include <iostream>
using namespace std;
// Function Prototype
void showSum(int, int, int);

int main()
{
   int value1, value2, value3;

   // Get three integers.
   cout << "Enter three integers and I will display ";
   cout << "their sum: ";
   cin >> value1 >> value2 >> value3;

   // Call showSum passing three arguments.
   showSum(value1, value2, value3);
   return 0;
}

//****************************************************************
 // Definition of function showSum. *
 // It uses three integer parameters. Their sum is displayed. *
 //****************************************************************
void showSum(int num1, int num2, int num3)
{
   cout << (num1 + num2 + num3) << endl;
}
```

# Program Output with Example Input Shown in Bold

```
Enter three integers and I will display their sum 4 8 7 [Enter] 19
```

In the function header for showSum, the parameter list contains three variable definitions separated by commas:

```
void showSum(int num1, int num2, int num3)
```