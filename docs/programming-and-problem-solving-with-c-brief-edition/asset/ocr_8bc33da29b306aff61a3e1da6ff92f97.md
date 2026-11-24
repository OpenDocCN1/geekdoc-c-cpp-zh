accesses the character at position 2 of the string (the third character) and copies it into letter. Calling at with a value that lies outside the allowable range will generate an error message.

# Converting to Lowercase and Uppercase

When working with character data, you may sometimes find that you need to convert a lowercase letter to uppercase, or vice versa. Fortunately, the programming technique required to do these conversions is easy—a simple call to a library function is all it takes. Through the header file <cctype>, the standard library provides two value-returning functions named toupper and tolower. Here are their descriptions:

| Header File | Function | Function Type | Function Value |
| :--- | :--- | :--- | :--- |
| <cctype> | toupper (ch) | char* | Uppercase equivalent of ch, if ch is a lowercase letter; ch, otherwise |
| <cctype> | tolower (ch) | char | Lowercase equivalent of ch, if ch is an uppercase letter; ch, otherwise |

*Technically, both the argument and the return value are of type int. Conceptually, the functions operate on character data.

The value returned by each function is just the original character if the condition is not met. For example, tolower(‘M’) returns the character ‘m’, whereas tolower(‘+’) returns ‘+’.

The following program uses toupper to ensure that the first letter of a string is uppercase. The first letter is accessed and changed to uppercase. Then the string is concatenated with the original string with the first character removed.

```
```cpp
//************************************************************
// This program demonstrates the use of substr and toupper
//************************************************************
#include <iostream>
#include <string>
#include <cctype>
using namespace std;

int main()
{
   string firstName = "mary";
   string lastName = "melrose";
   char ch;

   ch = toupper(lastName.at(0));
   lastName = ch + lastName.substr(1, lastName.length());
   ch = toupper(firstName.at(0));
   firstName = ch + firstName.substr(1, firstName.length());
   cout << firstName << " " <<
   lastName << endl;
   return 0;
}
```
```