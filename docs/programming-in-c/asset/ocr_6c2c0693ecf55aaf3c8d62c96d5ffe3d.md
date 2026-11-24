If the condition is false, then the statements in the `else` block, i.e., s2, will be executed, followed by the statement s3.

Statements s1 will not be executed at all when the condition becomes false. The usage of braces clearly brings out which statements belong to the `if` block and which to the `else` block.

Example E6x2 brings out the usage of if... else.

```
/*Example E6x2
This program demonstrates use of if... else*/
#include <stdio.h>
int main()
{
    unsigned int a,b;
    printf ("enter two integers\n");
    scanf("%u%u", &a, &b);
    if (a==b)
    {
        printf("you typed equal numbers\n");
    }
    else
    {
        printf("numbers not equal\n");
    }
}
```

> The output of the program when unequal numbers were keyed in, is as given below:
> enter two integers
> 17 13
> numbers not equal

# NESTING OF if...else STATEMENTS

We witnessed the use of a single `if` statement in the two examples seen so far. We saw `if` followed by `else` in the previous example. However, there is no restriction to the number of times `if` can be used in a program. This applies to `else` as well, but `else` can only follow an `if` statement.

Thus, we can have the following in a program:

```
{
if (condition)
{
if (condition2)
{statements-s1}
else
if (condition3)
{statements-s2,}
}
else
{statements-s4}
statements-s5
}
```