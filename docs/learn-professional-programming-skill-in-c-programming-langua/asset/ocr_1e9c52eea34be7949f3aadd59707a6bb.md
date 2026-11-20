# Actual and Formal Arguments

The arguments that are declared in the caller function and are transferred to the function call are called actual arguments while the arguments that are declared in the function declarator to hold the values of the actual arguments are called formal arguments. The following program explains the actual and formal arguments or parameters in details:

# Program # 2

```
#include<iostream>
#include<conio.h>
using namespace std;
int addition(int, int);	//Function prototype
int main()
{
int a = 2, b = 3;
cout<<addition(a, b);	// Actual Arguments
getch();
return 0;
}
int addition(int x, int y)	// Formal Arguments
{
return x + y;
}
```

# Rules for declaring User-defined Functions

Following are some fundamental rules that must be considered while declaring the Functions:

+   1) In a program two functions don't have the same identical names.
+   2) In a single program if two functions have the same identical names then their arguments or parameters must be different.
+   3) A function name always starts with an alphabetic letter or with an underscore character and cannot start with any numeric value for example, 2fun, and 34fun etc are not the