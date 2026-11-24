newline, creating a line break after the output.

You can also format the output using placeholders:

```
#include <stdio.h>
int main() {
    int num = 42;
    printf("The answer is %d.\n", num);
    return 0;
}
```

Here, %d is a placeholder for an integer, and the value of num will replace it in the output.

# Input Operations:

The scanf function is employed for reading input from the user. It uses format specifiers to determine the type of input expected. Consider the following example:

```
#include <stdio.h>
int main() {
    int userInput;
    printf("Enter an integer: ");
    scanf("%d", &userInput);
    printf("You entered: %d\n", userInput);
    return 0;
}
```

In this code, the program prompts the user to enter an integer, reads the input using scanf, and then prints the entered value.

It's important to note the use of the & operator before the variable name in scanf. This is necessary because scanf needs the memory address where the input should be stored.