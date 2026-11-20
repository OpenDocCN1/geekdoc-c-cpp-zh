```
int a, b = 10, c = 20;
}
```

# Method 6 (Dynamic Initialization: Value is allocated to a variable at runtime.):

# Example 6:

```
#include <stdio.h>
int main()
{
int a;
printf("Enter the value of a: ");
scanf_s("%d", &a);
printf("The entered value of a is: %d\n", a);
}
```

Output:

![](bbox=[0.26, 0.46, 0.73, 0.5])

# 3.2: Character

The purpose here is to teach you about the C character type and how to define, utilize, and display character variables in C. The char type is used by C to hold characters and letters. Nevertheless, the char type is an integer type since C holds integer numbers rather than the characters below. The computer must use numerical code to indicate characters to translate each integer to a corresponding character. ASCII, which refers to American Standard Code for Information Interchange, is the most often used numerical code.

The ASCII code is shown in the following table: