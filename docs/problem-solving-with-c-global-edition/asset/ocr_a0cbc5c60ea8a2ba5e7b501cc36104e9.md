# DISPLAY 8.2 C Strings to Integers (part 2 of 2)

```
cin.get(next);
}
digit_string[index] = '\0';
n = atoi(digit_string);
}
//Uses iostream:
void new_line()
void new_line()
{
using namespace std;
<The rest of the definition of new_line is given in Display 6.7>
```

# Sample Dialogue

Enter an integer and press Return: $ 100
That string converts to the integer 100
Again? (yes/no): yes
Enter an integer and press Return: 100
That string converts to the integer 100
Again? (yes/no): yes
Enter an integer and press Return: 99%
That string converts to the integer 99
Again? (yes/no): yes
Enter an integer and press Return: 23% &&& *12
That string converts to the integer 23312
Again? (yes/no): no

# DISPLAY 8.3 Robust Input Function (part 1 of 2)

```
//Demonstration program for improved version of get_int.

#include <iostream>
#include <cstdlib>
#include <cctype>
void read_and_clean(int& n);
//Reads a line of input. Discards all symbols except the digits. Converts
//the C string to an integer and sets n equal to the value of this integer.
void new_line();
//Discards all the input remaining on the current input line.
//Also discards the '\n' at the end of the line.
void get_int(int& input_number);
//Gives input_number a value that the user approves of.
```