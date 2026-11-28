12.6 Indicate whether the following strEMP function calls will return 0, a negative number, or a positive number. Refer to the ASCII table in Appendix A if necessary.

A) strEMP("ABC", "abc");
B) strEMP("Jill", "Jim");
C) strEMP("123", "ABC");
D) strEMP("Sammy", "Sally");

12.7 Complete the if statements in the following program skeleton.

```
#include <iostream>
using namespace std;

int main()
{
    const int LENGTH = 20;
    char iceCream[LENGTH];
    cout << "What flavor of ice cream do you like best? ";
    cin >> iceCream;
    cout << "Chocolate, Vanilla, or Pralines and Pecan? ";
    cin.getline(iceCream, LENGTH);
    cout << "Here is the number of fat grams for a half ";
    cout << "cup serving:\n";
    //
    // Finish the following if-else statement
    // so the program will select the ice cream entered
    // by the user
    //
    if
    // /* insert your code here */
    cout << "Chocolate: 9 fat grams.\n";
    else if (/* insert your code here */)
    cout << "Vanilla: 10 fat grams.\n";
    else if (/* insert your code here */)
    cout << "Pralines and Pecan: 14 fat grams.\n";
    else
    cout << "That's not one of our flavors!\n";

    return 0;
}
```

# 12.3 Conversions Between Numbers and Strings

**CONCEPT:** The C++ libraries provide classes that can be used to convert a string representation of a number to numeric form and vice versa.

There is a difference between a number that is stored as a string and one stored as a numeric value. The string "2679" isn't a number: it is a sequence of ASCII codes of the characters that form the individual digits of the number 2679. Because the string "2679" is not a number, the compiler will not allow arithmetic operations such as addition, multiplication, and division to be applied to it. Strings that represent numbers must first be converted to numeric form before they can be used with arithmetic operators.