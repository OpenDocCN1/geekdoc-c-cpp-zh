```
x = 10
a = 12
After function call
x = 10
```

Here the value of variable x is 10 before the function func_1() is called, after func_1() is called, the value of x inside main() is still 10. The changes made inside the function func_1() doesn't affect the value of x. This happens because when we pass values to the functions, a copy of the value is made and that copy is passed to the formal arguments. Hence Formal arguments work on a copy of the original value, not the original value itself, that's why changes made inside func_1() is not reflected inside main(). This process is known as passing arguments using Call by Value.

# 4.2 Working with functions continued......

# 4.2.1 Call by value in C

+   - In call by value method, the value of the actual parameters is copied into the formal parameters. In other words, we can say that the value of the variable is used in the function call in the call by value method.
+   - In call by value method, we cannot modify the value of the actual parameter by the formal parameter.
+   - In call by value, different memory is allocated for actual and formal parameters since the value of the actual parameter is copied into the formal parameter.
+   - The actual parameter is the argument which is used in the function call whereas formal parameter is the argument which is used in the function definition.

# 4.2.1.1 Call by Value Example:

# Example 7: Swapping the values of the two variables

```
#include <stdio.h>
void swap(int,int);
int main()
{
int a = 10;
int b = 20;
printf("Before swapping the values in main a = %d, b = %d\n",a,b);
```