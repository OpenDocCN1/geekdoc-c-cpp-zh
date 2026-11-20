# Program

```
/* Convert given year into its roman equivalent */
# include <stdio.h>
int romanise ( int, int, char ) ;
int main( )
{
    int yr ;
    printf ( "\nEnter year: " ) ;
    scanf ( "%d", &yr ) ;
    yr = romanise ( yr, 1000, 'm' ) ;
    yr = romanise ( yr, 500, 'd' ) ;
    yr = romanise ( yr, 100, 'c' ) ;
    yr = romanise ( yr, 50, 'l' ) ;
    yr = romanise ( yr, 10, 'x' ) ;
    yr = romanise ( yr, 5, 'v' ) ;
    yr = romanise ( yr, 1, 'i' ) ;
    return 0 ;
}
int romanise ( int y, int k, char ch )
{
    int i, j ;
    j = y / k ;
    for ( i = 1 ; i <= j ; i++ )
        printf ( "%c", ch ) ;
    return ( y - k * j ) ;
}
```

# Output

Enter year: 1988
mdccclxxxviii

![](bbox=[0.12, 0.79, 0.38, 0.83])

# [A] Point out the errors, if any, in the following programs:

```
(a) # include <stdio.h>
int addmult ( int, int )
int main( )
```