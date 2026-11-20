```
# include <stdio.h>
int main( )
{
    auto int i = 1;
    {
        auto int i = 2;
        {
            auto int i = 3 ;
            printf ( "%d", i ) ;
        }
        printf ( "%d ", i ) ;
    }
    printf ( "%d\n", i ) ;
    return 0 ;
}
```

The output of the above program would be 3 2 1. Note that the Compiler treats the three i's as different variables, since they are defined in different blocks. All three i's are available to the innermost printf( ). This is because the innermost printf( ) lies in all the three blocks (a block is all statements enclosed { }) in which the three i's are defined. This printf( ) prints 3 because all three i's are available, the one which is most local (nearest to printf( )) is given a priority.

Once the control comes out of the innermost block, the variable i with value 3 dies, and hence the i in the second printf( ) refers to i with value 2. Similarly, when the control comes out of the next innermost block, the third printf( ) refers to the i with value 1.

# Register Storage Class

The features of a register storage class variable are as follows:

+   - Storage: CPU registers.
+   - Default value: Garbage value.
+   - Scope: Local to the block in which the variable is defined.
+   - Life: Till the control remains within the block in which the variable is defined.

A value stored in a CPU register is accessed faster than the one that is stored in memory. Therefore, if a variable is used at many places in a