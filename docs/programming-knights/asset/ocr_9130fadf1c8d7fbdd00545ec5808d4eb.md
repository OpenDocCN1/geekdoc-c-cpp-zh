```
// Output the result to the screen.
if {worked == 1)
    printf("%d %d %d\n", op1, operation, op2, answer);
    return 0;
}
```

In this example, the switch statement expression is just a variable. (This is typically the case. It's rare that programmers put a complicated expression there, though it's syntactically valid.)

Furthermore, in this example, each label consists of exactly one case. In a future example we'll see how to handle multiple cases in one label. Finally, the amount of code for each case except the default is a single line, though you are allowed as many as you want without any extra braces. Notice that no extra braces were required for the two lines in the default case.

It should be very clear that depending on the value of operation, one of the four cases or the default is chosen. If one of the four cases is chosen, the appropriate single line is executed and the following break statement takes execution to the if statement at the end. If the operation isn't valid, we have two actions: print out an error messages and change our variable keeping track of whether or not the operation worked.

At the very end, if the operation was valid, we print out the calculation in its entirety.

# Scrabble Example

In the popular board game Scrabble, each letter is given a point value, ranging from 1 to 10. In this program, the user will enter a letter and its point value in Scrabble will be printed out.

```
#include <stdio.h>

int main() {
    char letter;
    int pta = 0;

    // Get the letter.
    printf("Enter an uppercase letter please.\n");
    scanf("%c", &letter);

    // Find its point value and assign it.
    switch (letter) {
        case 'A':
        case 'E':
```