# Back to Function Calls

Having had the first tryst with pointers, let us now get back to what we had originally set out to learn—the two types of function calls—call by value and call by reference.

In ‘call by value’ the ‘value’ of each actual argument in the call is copied into corresponding formal arguments of the called function. With this method, the changes made to the formal arguments in the called function have no effect on the values of actual arguments in the calling function. The following program illustrates the ‘Call by Value’:

```
# include <stdio.h>
void swapv ( int x, int y ) ;
int main( )
{
    int a = 10, b = 20 ;
    swapv ( a, b ) ;
    printf ( "a = %d b = %d\n", a, b ) ;
    return 0 ;
}
void swapv ( int x, int y )
{
    int t ;
    t = x ;
    x = y ;
    y = t ;
    printf ( "x = %d y = %d\n", x, y ) ;
}
```

The output of the above program would be:

```
x = 20 y = 10
a = 10 b = 20
```

Note that values of a and b remain unchanged even after exchanging the values of x and y.

In ‘call by reference’ the addresses of actual arguments in the call are copied into the formal arguments of the called function. This means that, using these addresses, we can access the actual arguments and hence can manipulate them. The following program illustrates this fact:

```
# include <stdio.h>
```