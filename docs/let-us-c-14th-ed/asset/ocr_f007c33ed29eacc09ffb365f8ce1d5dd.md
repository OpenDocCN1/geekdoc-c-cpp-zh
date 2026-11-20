(b) The loop came to an end because the value of i became equal to num.

When the loop terminates in the second case, it means that there was no number between 2 to num - 1 that could exactly divide num. That is, num is indeed a prime. If this is true, the program should print out the message “Prime number”.

The keyword break, breaks the control only from the while in which it is placed. Consider the following program, which illustrates this fact:

```
# include <stdio.h>
int main( )
{
    int i = 1, j = 1 ;
    while ( i++ <= 100 )
    {
        while ( j++ <= 200 )
        {
            if ( j == 150 )
                break ;
            else
                printf ( "%d %d\n", i, j ) ;
        }
    }
    return 0 ;
}
```

In this program when j equals 150, break takes the control outside the inner while only, since it is placed inside the inner while.

# The continue Statement

In some programming situations, we want to take the control to the beginning of the loop, bypassing the statements inside the loop, which have not yet been executed. The keyword continue allows us to do this. When continue is encountered inside any loop, control automatically passes to the beginning of the loop.

A continue is usually associated with an if. As an example, let's consider the following program:

```
# include <stdio.h>
```