```
printf("num2 = %lf", num2);
return 0;
}
```

Output:

![](bbox=[0.26, 0.2, 0.73, 0.225])

The %f format specifier prints the float value. Similarly, double numbers may be displayed by using %lf.

# Example 4: Print Characters

```
#include <stdio.h>
int main()
{
char chr1 = 'b';
printf("character = %c", chr1);
return 0;
}
```

Output:

![](bbox=[0.26, 0.525, 0.73, 0.55])

The %c format specifier is utilized to print char.

# C Input:

scanf() is among the most widely used functions in C programming, which is used to take input from the user. Using the scanf() method, you may read formatted data from conventional input devices like keyboards.

# Example 5: Integer Input/Output

```
#include <stdio.h>
int main()
{
    int cInteger;
    printf("Please enter an integer: ");
```