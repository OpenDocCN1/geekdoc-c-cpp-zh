# ## 4.2 Data output

There are two types of data output library functions: character output functions and formatted output functions, which are declared in the standard input/output header file as shown in Figure 4.6.

| Data output function | Character output function | Include the standard input/output header file #include <stdio.h> |
|---|---|---|
| | Formatted output function | |

Figure 4.6: Data output library functions.

# ## 4.2.1 Character output functions

putchar is a character output function, whose function signature and functionality are given in Figure 4.7. The “character” inside parentheses, which is either a character variable or a character literal, is the parameter of this function.

| Character output function | |
|---|---|
| Signature | putchar(character) |
| Functionality | Output a character represented by “character” to standard output devices (monitor) |

Figure 4.7: Character output function.

# ### Example 4.1 Character output function

The first program we write when learning to program is usually a program that prints on screen the following friendly words: “Hello, world!” We have seen this simplest C program in chapter “Introduction to Programs”. Now we are going to add a smiley face to the output to welcome everyone. The revised program is given below, where the comments explain the meaning of each putchar call.

```
#include <stdio.h>
int main(void)
{
    printf("Hello, world!\n");
    putchar(2); //Output a smiley face (ASCII value 2) to screen
    putchar('\n'); //Output a newline
    return 0;
}
```