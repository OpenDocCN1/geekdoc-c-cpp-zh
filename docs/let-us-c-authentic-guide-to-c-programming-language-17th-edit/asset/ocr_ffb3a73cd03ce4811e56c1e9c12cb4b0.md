```
# include <stdio.h>
int main( )
{
    int i, j, k ;
    for ( i = 1 ; i <= 3 ; i++ )
    {
        for ( j = 1 ; j <= 3 ; j++ )
        {
            if ( i == 3 && j == 3 && k == 3 )
                goto out ;
            else
                printf ( "%d %d %d\n", i, j, k ) ;
        }
    }
    out :
        printf ( "Out of the loops at last!\n" ) ;
    return 0 ;
}
```

Go through the program carefully and find out how it works. Also write a program to implement the same logic without using goto.

![](bbox=[0.12, 0.62, 0.38, 0.66])

# Problem 7.1

Write a menu driven program which has following options:

+   1. Factorial of a number
+   2. Prime or not
+   3. Odd or even
+   4. Exit

Once a menu item is selected the appropriate action should be taken and once this action is finished, the menu should reappear. Unless the user selects the 'Exit' option the program should continue to work.