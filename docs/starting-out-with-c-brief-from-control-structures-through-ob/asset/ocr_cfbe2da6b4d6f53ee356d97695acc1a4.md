# Program 6-7

```
// This program demonstrates a function with a parameter.
#include <iostream>
using namespace std;

// Function Prototype
void displayValue(int);

int main()
{
   cout << "I am passing several values to displayValue.\n";
   displayValue(5);   // Call displayValue with argument 5
   displayValue(10);  // Call displayValue with argument 10
   displayValue(2);   // Call displayValue with argument 2
   displayValue(16);  // Call displayValue with argument 16
   cout << "Now I am back in main.\n";
   return 0;
}

//****************************************************************
// Definition of function displayValue.                           *
// It uses an integer parameter whose value is displayed.         *
//****************************************************************
void displayValue(int num)
{
   cout << "The value is " << num << endl;
}
```

# Program Output

I am passing several values to displayValue.
The value is 5
The value is 10
The value is 2
The value is 16
Now I am back in main.

> **WARNING!** When passing a variable as an argument, simply write the variable name inside the parentheses of the function call. Do not write the data type of the argument variable in the function call. For example, the following function call will cause an error:
> 
> displayValue(int x); // Error!
> 
> The function call should appear as
> 
> displayValue(x);     // Correct

Each time the function is called in Program 6-7, num takes on a different value. Any expression whose value could normally be assigned to num may be used as an argument. For example, the following function call would pass the value 8 into num:

displayValue(3 + 5);