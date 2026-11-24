```
if(answer == 'Y' || answer == 'y')
    printf("\n\nMy name is BUSY BEE\n");
else
    printf("\n\nYou are good for nothing\n");
```

```
Output
Would you like to know my name?
Type Y for YES and N for NO: Y
My name is BUSY BEE.
Would you like to know my name?
Type Y for YES and N for NO: n
You are good for nothing
```

# Fig. 4.1 Use of getchar function to read a character from keyboard

The getchar function may be called successively to read the characters contained in a line of text. For example, the following program segment reads characters from keyboard one after another until the 'Return' key is pressed.

```
char character;
character = ' ';
while(character != '\n')
{
    character = getchar();
}
```

> **WARNING**
> The getchar() function accepts any character keyed in. This includes RETURN and TAB. This means when we enter single character input, the newline character is waiting in the input queue after getchar() returns. This could create problems when we use getchar() in a loop interactively. A dummy getchar() may be used to 'eat' the unwanted newline character. We can also use the fflush function to flush out the unwanted characters.

> **NOTE:** We shall be using decision statements like if...if...else and while extensively in this chapter. They are discussed in detail in Chapters 5 and 6.

# Example 4.2

The program of Fig. 4.2 requests the user to enter a character and displays a message on the screen telling the user whether the character is an alphabet or digit, or any other special character.

This program receives a character from the keyboard and tests whether it is a letter or digit and prints out a message accordingly. These tests are done with the help of the following functions:

```
isalpha(character)
isdigit(character)
```

For example, isalpha assumes a value non-zero (TRUE) if the argument character contains an alphabet; otherwise it assumes 0 (FALSE). Similar is the case with the function isdigit.

```
Program:
#include <stdio.h>
#include <ctype.h>
main()
{
    char character;
    printf("Press any key\n");
    character = getchar();
    if (isalpha(character) > 0)/* Test for letter */
        printf("The character is a letter.");
    else
        if (isdigit(character) > 0)/* Test for digit */
            printf("The character is a digit.");
        else
            printf("The character is not alphanumeric.");
}
Output
Press any key
h
The character is a letter.
Press any key
5
The character is a digit.
Press any key
*
The character is not alphanumeric.
```

# Fig. 4.2 Program to test the character type

C supports many other similar functions, which are given in Table 4.1. These character functions are contained in the file ctype.h and therefore the statement #include <ctype.h> must be included in the program.