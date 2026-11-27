These statements give the operator functions direct access to the FeetInches class's private members. Program 14-11 demonstrates how the overloaded operators work. (This file is also stored in the Student Source Code Folder Chapter 14\FeetInches Version 4.)

# Program 14-11

```
// This program demonstrates the << and >> operators,
// overloaded to work with the FeetInches class.
#include <iostream>
#include "FeetInches.h"
using namespace std;

int main()
{
   FeetInches first, second; // Define two objects.

   // Get a distance for the first object.
   cout << "Enter a distance in feet and inches.\n";
   cin >> first;

   // Get a distance for the second object.
   cout << "Enter another distance in feet and inches.\n";
   cin >> second;

   // Display the values in the objects.
   cout << "The values you entered are:\n";
   cout << "First " << " " << second << endl;
   return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter a distance in feet and inches.
Feet: **6 [Enter]**
Inches: **5 [Enter]**
Enter another distance in feet and inches.
Feet: **3 [Enter]**
Inches: **10 [Enter]**
The values you entered are:
6 feet, 5 inches and 3 feet, 10 inches

# Overloading the [] Operator

In addition to the traditional operators, C++ allows you to change the way the [] symbols work. This gives you the ability to write classes that have array-like behaviors. For example, the string class overloads the [] operator so you can access the individual characters stored in string class objects. Assume the following definition exists in a program:

```
string name = "William";
```

The first character in the string, 'W', is stored at name[0], so the following statement will display W on the screen.

```
cout << name[0];
```