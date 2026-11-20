```
printf ( "Sum of series = %f\n", sum );
return 0;
}
```

# Output

```
Sum of series = 2.718056
```

# Problem 6.3

Write a program to generate all combinations of 1, 2 and 3 using for loop.

# Program

```
/** Generate all possible combinations of 1 2 3 */
# include <stdio.h>
int main( )
{
 int i = 1, j = 1, k = 1 ;
 for ( i = 1 ; i <= 3 ; i++ )
 {
 for ( j = 1 ; j <= 3 ; j++ )
 {
 for ( k = 1 ; k <= 3 ; k++ )
 printf ( "%d %d %d\n", i, j, k ) ;
 }
 }
}
return 0 ;
}
```

# Output

```
1 1 1
1 1 2
..
..
2 1 1
..
..
2 3 3
```