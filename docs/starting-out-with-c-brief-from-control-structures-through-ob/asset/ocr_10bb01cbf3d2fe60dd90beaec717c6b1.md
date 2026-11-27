# Checkpoint

+   3.1 What header file must be included in programs using cin?

+   3.2 What type of variable is used to hold a C-string?

+   3.3 Write a definition statement for a character array named customer. It should be large enough to hold a string 52 characters in length.

+   3.4 TRUE or FALSE: cin requires the user to press the [Enter] key when finished entering data.

+   3.5 Assume value is an integer variable. If the user enters 3.14 in response to the following programming statement, what will be stored in value?
+   cin >> value;
+   A) 3.14
+   B) 3
+   C) 0
+   D) Nothing. An error message is displayed.

+   3.6 A program has the following variable definitions.
+   long miles;
+   int feet;
+   float inches;
+   Write one cin statement that reads a value into each of these variables.

+   3.7 The following program will run, but the user will have difficulty understanding what to do. How would you improve the program?

```
// This program multiplies two numbers and displays the result.
#include <iostream>
using namespace std;
int main()
{
   double first, second, product;

   cin >> first >> second;
   product = first * second;
   cout << product;
   return 0;
}
```

+   3.8 Examine the following program.

```
#include <iostream>
using namespace std;
int main()
{
   char name[21];

   cout << "What is your name? ";
   cin >> name;
   cout << "Hello " << name << endl;
   return 0;
}
```