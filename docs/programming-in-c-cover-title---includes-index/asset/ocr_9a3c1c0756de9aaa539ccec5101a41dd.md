# 16. If I use the function scanf with %c format specifier to read a Y/N response, the latter input gets skipped. Why? How can I rectify this problem?

This problem occurred because the new line character is left in the standard input stream stdin after reading the Y/N response. The problem can be rectified by flushing the stream stdin after reading the Y/N response using the function call flush(stdin).

Backward Reference: Refer Question number 15 and its answer in Chapter 6 for a similar problem.

# 17. How can I check whether a given stream is associated with a terminal?

Whether a stream is associated with a terminal or a data file can be determined by checking the _F_TERM flag the member flags of the stream. The following piece of code illustrates such a test:

```
#include<stdio.h>
main()
{
FILE *fp=fopen("abc.txt","w");
if((fp->flags & F_TERM) == F_TERM)
printf("Stream fp is associated with a terminal\n");
else
printf("Stream fp is not associated with a terminal\n");
if(stdout->flags & F_TERM == F_TERM)
printf("Stream stdout is associated with a terminal\n");
else
printf("Stream stdout is not associated with a terminal\n");
}
```

The mention piece of code on execution outputs:
Stream fp is not associated with a terminal
Stream stdout is associated with a terminal

# 18. I have written the following piece of code to determine whether the standard error stream stderr is associated with a terminal or not:

```
#include<stdio.h>
main()
{
if(stderr->flags & F_TERM == F_TERM)
printf("The stream stderr is associated with a terminal");
else
printf("The stream stderr is not associated with a terminal");
}
```

The mentioned piece of code on execution outputs "The stream stderr is not associated with a terminal", although the stream stderr is associated with the terminal (i.e. screen). Why?

This problem occurred because the precedence of the bitwise AND operator (&) and the equality operator (==) has not been taken into consideration. The equality operator (==) has not been taken into consideration. The equality operator has a higher precedence than bitwise AND operator. Thus, the equality operator operates first and the expression F_TERM == F_TERM evaluates to true (i.e. 1). Now, the expression stderr->flags & 1 is evaluated and it evaluates to false because the LSB of the member flags of the stream stderr is 0 since it is an output stream. The problem can be rectified by parenthesizing the sub-expression stderr->flags & F_TERM. The rectified expression can be written as (stderr->flags & F_TERM)==F_TERM.