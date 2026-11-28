# A HANDY CHART

There are numerous character literals, or escape sequence codes, to choose from. We therefore thought it would be good for you to have a handy chart available, for those times when you need to insert a code.

| ESCAPE SEQUENCE CODE | CHARACTER |
| :--- | :--- |
| \\ | Backslash |
| \' | Single Quote |
| \" | Double Quote (Speech Marks) |
| \? | Question Mark |
| \a | Alert/Alarm |
| \b | Backspace |
| \f | Form Feed |
| \n | New Line |
| \r | Carriage Return |
| \t | Horizontal Tab |
| \v | Vertical Tab |
| \0 | Null Character |
| \xxxxxx | Unicode (UTF-8) |
| \xxxxxxxxx | Unicode (UTF-16) |

# UNICODE CHARACTERS (UTF-8)

Unicode characters are symbols or characters that are standard across all platforms. For example, the copyright symbol, that can be entered via the keyboard by entering the Unicode code, followed by ALT-X. In the case of the copyright symbol enter: 00A9 Alt+X. In C++ code, you would enter:

```
#include <iostream>
using namespace std;
int main ()
{
    cout << "\u00A9";
}
```

![](bbox=[0.51, 0.53, 0.93, 0.7])

# UNICODE CHARACTER TABLE

A complete list of the available Unicode characters can be found at www. unicode-table.com/en/. Hover your mouse over the character to see its unique code to enter in C++.

![](bbox=[0.37, 0.73, 0.93, 0.94])