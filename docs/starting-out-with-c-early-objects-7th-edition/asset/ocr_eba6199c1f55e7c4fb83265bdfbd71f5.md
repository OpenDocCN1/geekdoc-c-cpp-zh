```
```cpp
// This program demonstrates the stringy class. We wrote to
// comply this program with stringy.cpp.
#include <iostream>
#include "stringy.h"
using namespace std;

int main()
{
    stringy name("Billy"), name2("Joe");
    stringy string1("Hello");
    stringy string2("ABC"), string3("DEF");
    cout << "name1 = " << name1.getValue() << endl;
    cout << "name2 = " << name2.getValue() << endl;
    cout << "string1 = " << string1.getValue() << endl;
    cout << "string2 = " << string2.getValue() << endl;
    cout << "string3 = " << string3.getValue() << endl;
    if (name == "name2")
        cout << "name1 is equal to name2.";
    else
        cout << "name1 is not equal to name2.";
    if (name2 == "Joe")
        cout << "name2 is equal to joe.";
    else
        cout << "name2 is not equal to joe.";
    if (string1 > string2)
        cout << "string1 is greater than string2.";
    else
        cout << "string1 is not greater than string2.";
    if (string1 < string2)
        cout << "string1 is less than string2.";
    else
        cout << "string1 is not less than string2.";
    if (string1 >= string2)
        cout << "string1 is greater than or equal to "
```
```