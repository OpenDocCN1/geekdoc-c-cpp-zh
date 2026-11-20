Remember that when you run this program, the addresses that get printed might turn out to be something different than the ones shown in Figure 9.3. However, for any addresses, the relationship between i, j and k would remain same.

Observe how the variables j and k have been declared,

```
int i, *j, **k;
```

Here, i is an ordinary int, j is a pointer to an int (often called an integer pointer), whereas k is a pointer to an integer pointer.

We can extend the above program still further by creating a pointer to a pointer to an integer pointer. Likewise, there can be a pointer to a pointer to a pointer to a pointer. There is no limit on how far can we go on extending this definition. Possibly, till the point we can comprehend it. And that point of comprehension is usually a pointer to a pointer. Beyond this, one rarely requires to extend the definition of a pointer. But just in case...

# Back to Function Calls

Having had the first tryst with pointers, let us now get back to what we had originally set out to learn—the two types of function calls—call by value and call by reference.

In 'call by value' the 'value' of each actual argument in the call is copied into corresponding formal arguments of the called function. With this method, the changes made to the formal arguments in the called function have no effect on the values of actual arguments in the calling function. The following program illustrates the 'Call by Value':

```
#include <stdio.h>
void swapv ( int x, int y );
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
```