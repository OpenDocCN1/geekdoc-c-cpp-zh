# Program 2-12 (continued)

# Program Output

A
B

Figure 2-3 illustrates that when characters, such as A, B, and C, are stored in memory, it is really the numbers 65, 66, and 67 that are stored.

# Character Literals

Although Program 2-12 nicely illustrates the way characters are represented by numbers, it isn’t necessary to work with the ASCII codes themselves. Program 2-13 is another version that works that same way.

# Figure 2-3

![](bbox=[0.33, 0.385, 0.67, 0.515])

Program 2-13 assigns character literals to the variable `letter`. Any time a program works with a character, it internally works with the code that represents that character, so this program is still assigning the values 65 and 66 to `letter`.

# Program 2-13

```
// This program uses character literals.
#include <iostream>
using namespace std;

int main()
{
   char letter;

   letter = 'A';
   cout << letter << endl;
   letter = 'B';
   cout << letter << endl;
   return 0;
}
```

# Program Output

A
B