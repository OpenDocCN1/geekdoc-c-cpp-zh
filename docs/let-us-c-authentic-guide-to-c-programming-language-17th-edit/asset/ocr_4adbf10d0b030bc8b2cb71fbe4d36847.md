executed. So irrespective of whether the condition evaluates to true or false, **print()** is bound to get executed. Remember that compiler would not point out this as an error, since as far as the syntax is concerned, nothing has gone wrong but the logic has certainly gone awry.

![](bbox=[0.13, 0.21, 0.38, 0.25])

# Problem 3.1

If cost price and selling price of an item is input through the keyboard, write a program to determine whether the seller has made profit or incurred loss. Also determine how much profit he made or loss he incurred.

# Program

```
/* Calculate profit or loss */
# include <stdio.h>
int main( )
{
    int cp, sp ;
    printf ( "\nEnter cost price and selling price: " ) ;
    scanf ( "%f %f", &cp, &sp ) ;
    p = sp - cp ;
    l = cp - sp ;
    if ( p > 0 )
        printf ( "The seller made a profit of Rs. %f\n", p ) ;
    if ( p < 0 )
        printf ( "The seller incurred loss of Rs. %f\n", l ) ;
    if ( p == 0 )
        printf ( "There is no loss, no profit\n" ) ;
    return 0 ;
}
```

# Output

Enter cost price and selling price: 25 15
The seller incurred loss of Rs. 10.000000