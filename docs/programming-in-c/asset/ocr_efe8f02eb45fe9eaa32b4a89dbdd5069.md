This is possible by using the `getch()` or `getche()` functions.

Either of the functions can be used to get one character from the standard input device, i.e., the keyboard, without the need to hit the Return key. The `getch()` function gets the character typed without displaying it on the monitor. The function `getche()` gets the character by echoing it on the screen, i.e., displaying the character typed; otherwise there is no difference in their operation. There is no need to press the Enter key in either of these cases. However, the declarations for these library functions are defined in `<conio.h>` and hence `conio.h` has to be included in the program whenever `getch()`, `getche()` and `putch()` are used. Note that some compilers do not support `<conio.h>`. In such a case we cannot use these three functions.

The counterpart for `getch()` is `putch()`. Example E4x9 illustrates the use of these functions for getting and printing single characters.

```
/*Example E4x9*/
/*Input and output of a character through getch() and putch()*/
#include<stdio.h>
#include<conio.h>/*conio.h required*/
int main()
{
    char alpha;
    printf("Enter a character\n");
    alpha=getch();
    putch(alpha);
}
```

**Output of program**
Enter a character
J

Note that in this case, as soon as you type any letter, the letter J appears. It is due to the execution of the last statement and not what was typed. However, the character typed does not show up, and hence you see only one J.

Exercise 4: Try writing a program using `getche()` and in the same program also use `putch()` and `putchar()`. You will find that both `putch()` and `putchar()` function in the same manner.

Note: The input/output functions `gets()` and `puts()` pertain to the strings. We will see them later.

# SUMMARY

In this chapter, we have learnt the input and output from the standard input and output devices, namely the keyboard and console video monitor.

The `scanf()` function can be used to read an integer or float or char from the keyboard or other input devices, but the `scanf()` function requires specification of the corresponding conversion character or format specifiers. Similarly, the `printf()` function can be invoked to print all the data types, but requires specification of the corresponding format using format specifiers.

We also saw that by specifying the appropriate format specifiers, an integer output can be printed in different forms such as octal numbers, hexadecimal numbers. Formats for the integer and float were