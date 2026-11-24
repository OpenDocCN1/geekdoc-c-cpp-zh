```
return 0;
}
```

In this example, the program checks if the variable ‘number’ is greater than 0. If the condition is true, it prints a message indicating that the number is positive. You can extend this with ‘else if’ and ‘else’ clauses for additional conditions:

```
#include <stdio.h>
int main() {
 int number = 0;
 if (number > 0) {
 printf("The number is positive.\n");
 } else if (number < 0) {
 printf("The number is negative.\n");
 } else {
 printf("The number is zero.\n");
 }
 return 0;
}
```

Here, the program checks if the number is positive, negative, or zero, printing the corresponding message.

# Looping Constructs (while, for, do-while):

Looping constructs in C facilitate the repetition of a block of code as long as a certain condition is met. Let’s explore the three main types of loops in C.

# While Loop:

The ‘while’ loop continues executing as long as the given condition is true. For example, let’s print numbers from 1 to 5 using a ‘while’ loop: