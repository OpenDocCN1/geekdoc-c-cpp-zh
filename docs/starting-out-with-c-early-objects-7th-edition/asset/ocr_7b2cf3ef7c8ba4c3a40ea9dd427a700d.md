they will be terminated this way.
If we wanted to process the string character by character, like a regular array, we could do so. For example the statement
cout << name[0]; would print the letter H, and so on.

Program 8-12 illustrates character processing. It reads in a string and then counts the number of vowels in the string. The string class member function length() is used to determine how many characters are in the string.

# Program 8-12

```
// This program illustrates how a string can be processed as an array
// of individual characters. It reads in a string, then counts the
// number of vowels in the string.
//

#include <iostream>
#include <string> // Needed to use string objects
#include <cctype> // Needed for the toupper function
using namespace std;

int main()
{
    char ch;
    int vowelCount = 0;
    string sentence;

    cout << "Enter any sentence you wish and I will\n";
    cout << "tell you how many vowels are in it.\n";
    getline(cin, sentence);
```