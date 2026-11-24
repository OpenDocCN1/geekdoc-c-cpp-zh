```
{
int testInteger = 5;
printf("Number = %d", testInteger);
return 0;
}
```

# OUTPUT

```
Number = 5
```

We use %d format specifier to print int types. Here, the %d inside the quotations will be replaced by the value of test Integer.

# Example 3: float and double Output

```
#include <stdio.h>
int main()
{
    float number1 = 13.5;
    double number2 = 12.4;
    printf("number1 = %f\n", number1);
    printf("number2 = %lf", number2);
    return 0;
}
```

# OUTPUT

```
number1 = 13.500000
number2 = 12.400000
```

To print float, we use %f format specifier. Similarly, we use %lf to print double values.

# Example 4: Print Characters

```
#include <stdio.h>
int main ()
{
    char chr = 'a';
    printf("character = %c", chr);
    return 0;
}
```

# OUTPUT

```
character = a
```

To print char, we use %c format specifier.

# Input Functions:

In C programming, scanf() is one of the commonly used function to take input from the user. The scanf() function reads formatted input from the standard input such as keyboards.