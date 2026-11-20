may choose a different location for storing the value 3. The important point is, i's address in memory is a number.

![](bbox=[0.28, 0.18, 0.72, 0.28])

Figure 9.1

We can print this address number through the following program:

```
#include <stdio.h>
int main( )
{
    int i = 4 ;
    printf ( "\nAddress of i = %u", &i ) ;
    printf ( "\nValue of i = %d", i ) ;
    printf ( "\nValue of i = %d", *( &i ) ) ;
    return 0 ;
}
```

The output of the above program would be:

```
Address of i = 65524
Value of i = 3
Value of i = 3
```

The '&' used in the first printf() is 'address of' operator. The expression &i returns the address of the variable i, which in this case happens to be 65524. Since 65524 represents an address, there is no question of a sign being associated with it. Hence it is printed out using %u, which is a format specifier for printing an unsigned integer. We have been using the '&' operator all the time in the scanf() statement.

The other pointer operator available in C is '*', called 'value at address' operator. It is being used in the third printf(). It gives the value stored at address 65524, which is 3. The 'value at address' operator is also called 'indirection' operator.

Note that printing the value of '*(&i)' is same as printing the value of i.