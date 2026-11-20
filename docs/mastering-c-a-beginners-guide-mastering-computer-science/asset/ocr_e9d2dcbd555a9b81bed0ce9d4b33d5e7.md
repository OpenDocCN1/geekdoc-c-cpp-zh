Additional Operators worth-mentioning include the following:

| Operator | Description | Example |
| :--- | :--- | :--- |
| Sizeof() | Yields the size of a specified variable | Sizeof(a), where a is the integer will return 4 |
| & | Return the address of a variable | &a; returns the actual address of the variable |
| * | Pointer to a variable | *a; |
| ?: | Conditional Expression | If condition is true? Then value x: Otherwise value Y |

To illustrate with an example:11

```
/*A C Program for Misc. Operators*/
#include <stdio.h>
int main()
{
 int num1 = 4;
 short num2;
 double num3;
 int * ptr;

/* example of sizeof operator */
 printf("Line 1 - Size of variable num1 = %d\n", sizeof( num1) );
 printf("Line 2 - Size of variable num2 = %d\n", sizeof(num2) );
 printf("Line 3 - Size of variable num3= %d\n", sizeof(num3) );
```