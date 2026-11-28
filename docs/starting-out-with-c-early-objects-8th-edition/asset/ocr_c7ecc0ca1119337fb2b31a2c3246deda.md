# Program 2-5 (continued)

```
Program Output
The following items were top sellers
during the month of June:
Computer games
Coffee
Aspirin
```

> > NOTE: The last character in endl is the lowercase letter L, not the number one.

Every time cout encounters an endl stream manipulator it advances the output to the beginning of the next line for subsequent printing. The manipulator can be inserted anywhere in the stream of characters sent to cout, as long as it is outside the double quotes. Notice that an endl is also used at the end of the last line of output.

Another way to cause subsequent output to begin on a new line is to insert a \n inside a string that is being output. Program 2-6 does this.

# Program 2-6

```
// Another well-adjusted printing program
#include <iostream>
using namespace std;

int main()
{
   cout << "The following items were top sellers\n";
   cout << "during the month of June:\n";
   cout << "Computer games\nCoffee";
   cout << "\nAspirin\n";
   return 0;
}
```

```
Program Output
The following items were top sellers
during the month of June:
Computer games
Coffee
Aspirin
```

\n is an example of an escape sequence. Escape sequences are written as a backslash character (\\ ) followed by a control character and are used to control the way output is displayed. There are many escape sequences in C++. The newline escape sequence (\n) is just one of them.

When cout encounters \n in a string, it doesn’t print it on the screen. Instead it interprets it as a special command to advance the output cursor to the next line. You have probably noticed that inserting the escape sequence requires less typing than inserting endl. That’s why some programmers prefer it.