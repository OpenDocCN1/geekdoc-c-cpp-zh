be used again later in other programs.)

# Program 7-13

```
// This program uses the charArray class and demonstrates its
// capabilities. This file should be combined into a project
// that includes charArray.h and charArray.cpp files.
// Gaddis, Chapter 9, Problem 14
// Modified by:
// Date:

#include <iostream>
using namespace std;

int main()
{
    char ch;

    // Hold user input
    CharArray input("J", "KR");    // Create a CharArray object named
                                   // input. The valid characters entered
                                   // characters are in the range J - N

    // Prompt the user to enter a letter
    cout << "Enter any of the characters J, K, R, S, or N.\n";
    cout << "Typing 'b' will stop this program.\n\n";

    // Call an input member function to accept the user input and
    // validate it before returning it to be assigned to variable ch
    ch = input.getLetter(ch);

    // Continue allowing letters to be entered until an 'N' is input
    while (ch != 'N')
    {
        cout << "You entered " << ch << endl << endl;
    }

    ch = input.getLetter(ch);

    cout << "\n";
    return 0;
}
```

Program Output with Example Input Shown in Bold

Enter any of the characters J, K, R, S, or N.
Typing 'b' will stop this program.
[Enter]
You entered J
[Enter]
You entered K
[Enter]
You entered S
[Enter]
You entered N
[Enter]