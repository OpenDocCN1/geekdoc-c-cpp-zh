# Overloading the Postfix ++ Operator

Overloading the postfix ++ operator is only slightly different than overloading the prefix version. Here is the function that overloads the postfix operator with the FeetInches class:

```
FeetInches FeetInches::operator++(int)
{
   FeetInches temp(feet, inches);
   feet++;
   inches++;
   simplify();
   return temp;
}
```

The first difference you will notice is the use of a dummy parameter. The word int in the function's parentheses establishes a nameless integer parameter. When C++ sees this parameter in an operator function, it knows the function is designed to be used in postfix mode. The second difference is the use of a temporary local variable, the temp object. temp is initialized with the feet and inches values of the object making the function call. temp, therefore, is a copy of the object being incremented, but before the increment takes place. After inches is incremented and the simplify function is called, the contents of temp is returned. This causes the postfix operator to behave correctly in a statement like this:

```
distance2 = distance1++;
```

You will find a version of the FeetInches class with the overloaded prefix and postfix ++ operators stored in the Student Source Code Folder Chapter 14\FeetInches Version 2. In that folder you will also find Program 14-9, which demonstrates these overloaded operators.

# Program 14-9

```
1 // This program demonstrates the FeetInches class's overloaded
2 // prefix and postfix ++ operators.
3
4 #include <iostream>
5 #include "FeetInches.h"
6 using namespace std;
7
8 int main()
9 {
10   int count; // Loop counter
11
12   // Define a FeetInches object with the default
13   // value of 0 feet, 0 inches.
14   FeetInches first;
15
16   // Define a FeetInches object with 1 foot 5 inches.
17   FeetInches second(1, 5);
```