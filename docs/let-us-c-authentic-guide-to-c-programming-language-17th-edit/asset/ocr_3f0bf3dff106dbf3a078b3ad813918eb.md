The programs that we have developed so far used either a sequential or a decision control instruction. These programs were of limited nature, because when executed, they always performed the same series of actions, in the same way, exactly once. In programming, we frequently need to perform an action over and over, often with variations in the details each time. The mechanism which meets this need is the ‘Loop Control Instruction’, and loops are the subject of this chapter.

# Loops

The versatility of computer lies in its ability to perform a set of instructions repeatedly. This involves repeating some portion of the program either a specified number of times or until a particular condition is satisfied. This repetitive operation is done through a loop control instruction. There are three ways to repeat a part of a program. They are:

+   (a) Using a while statement
+   (b) Using a for statement
+   (c) Using a do-while statement

Let us begin by understanding the while loop.

# The while Loop

The while loop is ideally suited for situations where we wish to repeat some instructions a fixed number of times. For example, we may wish to calculate simple interest for 3 sets of values of principal, number of years and rate of interest. Here is the program that can achieve this...

```
/* Calculation of simple interest for 3 sets of p, n and r */
#include <stdio.h>
int main( )
{
    int p, n, count ;
    float r, si ;
    count = 1 ;
    while ( count <= 3 )
    {
        printf( "\nEnter values of p, n and r " ) ;
        scanf( "%d %d %f", &p, &n, &r ) ;
        si = p * n * r / 100 ;
        printf( "Simple interest = Rs. %f\n", si ) ;
    }
}
```