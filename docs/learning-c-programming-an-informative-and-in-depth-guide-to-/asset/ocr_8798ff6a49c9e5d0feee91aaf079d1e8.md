# 4. Infinite Loop

When a piece of code does not have a functioning exit, it is known as an infinite loop (endless loop). This happens when a predicate always returns true. This is usually a mistake.

Example 5:

```
// C program to demonstrate infinite loops
// using for and while
// Uncomment the sections to see the output

#include <stdio.h>

int main ()
{
    int i;

    // This is an infinite for loop as the condition
    // expression is blank
    for ( ; ; )
    {
        printf("This loop will run forever.\n");
    }

    // This is an infinite for loop as the condition
    // given in while loop will keep repeating infinitely
    /*
    while (i != 0)
    {
        i-- ;
        printf( "This loop will run forever.\n");
    }
}
```