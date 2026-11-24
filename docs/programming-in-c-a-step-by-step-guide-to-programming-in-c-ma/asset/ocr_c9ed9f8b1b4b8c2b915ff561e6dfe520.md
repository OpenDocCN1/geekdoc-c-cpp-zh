information permanently throughout the execution of a program. Static variables can be utilized within the function in the same manner as other variables. They cannot be accessed outside of their defining function.

In order to declare a static variable the keyword static is used as shown below:
static int count;

You can define automatic or static variables having the same name as global variables. In such situations the local variables will take precedence over the global variables, though the values of global variables will be unaffected by any manipulation of the local variables.

Initial values can be included in static variable declaration. The rules associated with the initialization remain same as the initialization of automatic or global variables. They are:

+   1. The initial values must be constants, not expressions.
+   2. The initial values are assigned to their respective variables at the beginning of the program execution. The variables retain these values throughout the life of the program, unless different values are assigned during the course of computation.
+   3. Zeros will be assigned to all static variables whose declarations do not include explicit initial values.

# Program 6.3: Program to generate Fibonacci numbers.

```
#include<stdio.h>
main()
{
int count, n;
long int fib(int);
```