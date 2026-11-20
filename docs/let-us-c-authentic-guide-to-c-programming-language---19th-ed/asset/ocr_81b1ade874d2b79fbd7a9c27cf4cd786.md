programming situation, it seems easy to use a **goto** to take the control where you want. However, almost always, there is a more elegant way of writing the same program using **if, if, while, do-while** and **switch**. These constructs are far more logical and easier to understand.

The only programming situation in favor of using **goto** is when we want to take the control out of the loop that is contained in several other loops. The following program illustrates this:

```
# include <stdio.h>
int main( )
{
    int i, j, k ;
    for ( i = 1 ; i <= 3 ; i++ )
    {
        for ( j = 1 ; j <= 3 ; j++ )
        {
            for ( k = 1 ; k <= 3 ; k++ )
            {
                if ( i == 3 && j == 3 & k == 3 )
                goto out ;
                else
                printf ( "%d %d %d\n", i, j, k ) ;
            }
        }
    }
    out :
    printf ( "Out of the loops at last\n" ) ;
    return 0 ;
}
```

Go through the program carefully and find out how it works. Also write a program to implement the same logic without using **goto**.

![](bbox=[0.24, 0.71, 0.42, 0.73])

# Problem 7.1

Write a menu driven program which has following options:

+   1. Factorial of a number
+   2. Prime or not