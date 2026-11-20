```
#include <stdio.h>
int main()
{
    auto int i = 1;
    {
        auto int i = 2;
        {
            auto int i = 3 ;
            printf ( "%d", i ) ;
        }
        printf ( "%d", i ) ;
    }
    printf ( "%d\n", i ) ;
    return 0 ;
}
```

The output of the above program would be:

3 2 1

Note that the Compiler treats the three i's as totally different variables, since they are defined in different blocks. All three i's are available to the innermost printf( ). This is because the innermost printf( ) lies in all the three blocks (a block is all statements enclosed within a pair of braces) in which the three i's are defined. This printf( ) prints 3 because when all three i's are available, the one which is most local (nearest to printf( )) is given a priority.

Once the control comes out of the innermost block, the variable i with value 3 is lost, and hence the i in the second printf( ) refers to i with value 2. Similarly, when the control comes out of the next innermost block, the third printf( ) refers to the i with value 1.

Understand the concept of life and scope of an automatic storage class variable thoroughly before proceeding with the next storage class.

# Register Storage Class

The features of a variable defined to be of register storage class are as under: