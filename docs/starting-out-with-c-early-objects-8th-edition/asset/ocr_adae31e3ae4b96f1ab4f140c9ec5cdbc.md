```
{
    T temp = a;
    a = b;
    b = temp;
}
```

Such a template function is available in the libraries that come with standard C++ compilers. The function is declared in the algorithm header file. Program 16-7 demonstrates the use of this library template function to swap contents of pairs of variables.

# Program 16-7

```
// This program demonstrates the use of the swap
// function template.
#include <iostream>
#include <string>
#include <algorithm> // Needed for swap
using namespace std;

int main()
{
   // Get and swap two chars
   char firstChar, secondChar;
   cout << "Enter two characters: ";
   cin >> firstChar >> secondChar;
   swap(firstChar, secondChar);
   cout << firstChar << " " << secondChar << endl;

   // Get and swap two ints
   int firstInt, secondInt;
   cout << "Enter two integers: ";
   cin >> firstInt >> secondInt;
   swap(firstInt, secondInt);
   cout << firstInt << " " << secondInt << endl;

   // Get and swap two strings
   cout << "Enter two strings: ";
   string firstString, secondString;
   cin >> firstString >> secondString;
   swap(firstString, secondString);
   cout << firstString << " " << secondString << endl;
   return 0;
}
```

```
Program Output With Example Input Shown in Bold
Enter two characters: a b[Enter]
b a
Enter two integers: 12 45[Enter]
45 12
Enter two strings: Ronald Reagan[Enter]
Reagan Ronald
```