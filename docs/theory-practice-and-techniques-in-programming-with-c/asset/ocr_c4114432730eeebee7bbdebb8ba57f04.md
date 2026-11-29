| \a | Alert or bell |
| --- | --- |
| \b | Backspace |
| \f | Form feed |
| \n | Newline |
| \r | Carriage return |
| \t | Horizontal tab |
| \v | Vertical tab |
| \ooo | Octal number of one to three digits |
| \xhh... | Hexadecimal number of one or more digits |

Following is the example to show few escape sequence characters:

```
#include <iostream>  
using namespace std;  

int main() {  
  cout << "Hello\tWorld\n\n";  
  return 0;  
}
```

When the above code is compiled and executed, it produces the following result:  
Hello  World  
String literals

String literals are enclosed in double quotes. A string contains characters that are similar to character literals: plain characters, escape sequences, and universal characters.

You can break a long line into multiple lines using string literals and separate them using whitespaces.

Here are some examples of string literals. All the three forms are identical strings.  
"hello, dear"