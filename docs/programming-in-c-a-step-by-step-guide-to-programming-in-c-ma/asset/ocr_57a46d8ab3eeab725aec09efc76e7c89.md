into the variable. The return value of scanf() is the number of variables that were successfully assigned values, or EOF if there is an error.

# **Program 3.7: Program to use scanf() to read integers, floats, characters and strings from the user.**

```
#include<stdio.h>
main()
{
int i;
float f;
char c;
char str[10];
scanf("%d %f %c %s", &i, &f, &c, str);
printf("%d %f %c %s", i, f, c, str);
}
```

Execute this program and observe the result.

Note that for a scanf() function, the addresses of the variable are used as the arguments for an int, float and a char type variable. But this is not true for a string variable because a string name itself refers to the address of a string variable.

A s-control character is used to enter strings to string variables. A string that includes whitespace characters can not be entered. There are ways to work with strings that include whitespace characters. One way is to use the getchar() function within a loop. Another way is to use gets() function which will be discussed later.