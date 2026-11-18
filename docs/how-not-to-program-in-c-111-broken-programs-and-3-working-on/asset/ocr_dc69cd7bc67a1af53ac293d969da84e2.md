# Program 11: Two Files Is Too Many

This is another way of doing "Hello World" and screwing up. What's happening?

File: sub.cpp

```
// The string to print
char str[] = "Hello World!\n";
```

File: main.cpp

```
/**********************************************************************
 * print string -- Print a simple string.                              *
 **********************************************************************/
#include <iostream>
extern char *str;         // The string to print
int main()
{
    std::cout << str << std::endl;
    return (0);
}
```

(Next Hint 269. Answer 7.)

A programmer I know thought he'd figured out how never to get a parking ticket. His three choices for personalized license plates were 1) OOOOOO, 2) OOOOOO, and 3) l11111. He figured that if a policeman did spot the car, the letter "O" and digit "0" look so much alike that it would be next to impossible to copy down the license plate correctly.

Unfortunately, his plan didn't work. The DMV clerk who issued the plates got confused and he wound up with a plate reading "OOOOOOO".