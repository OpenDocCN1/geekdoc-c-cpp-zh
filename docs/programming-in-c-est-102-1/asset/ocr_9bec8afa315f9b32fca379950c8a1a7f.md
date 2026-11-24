+   Not needed if the user-defined function is defined before the function is called.

# A Return statement

+   Return 0: This statement in the main function means that the program executed successfully. Syntax--return 0;

+   Return value: This statement in the user defined function means that the program will return a value back to the main program. Syntax--return x;

+   Return expression: This statement in the user defined function means that the program will first execute the expression and then return the value back to the main program. Syntax--return (x*y/z);

+   Return: The return statement does not return value to the caller. Syntax--return;

# 4.1.7 Different aspects of function calling in C

A function may or may not accept any argument. It may or may not return any value. Based on these facts, there are four different aspects of function calls.

+   Function without arguments and without return value

+   Function without arguments and with return value

+   Function with arguments and without return value

+   Function with arguments and with return value

# 4.1.7.1 Function without arguments and without return value

# Example 2: Checking a given number is prime or not.

```
#include <stdio.h>
void checkPrimeNumber();
int main()
{
checkPrimeNumber();
return 0;
}
//returns no value and no argument passed
void checkPrimeNumber()
{
int n, i, flag = 0;
printf("Enter a positive integer: ");
scanf("%d",&n);
```

![](bbox=[0.117, 0.925, 0.226, 0.965])