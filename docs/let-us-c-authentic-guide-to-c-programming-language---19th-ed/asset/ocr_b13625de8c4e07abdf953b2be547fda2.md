```
}
```

# Output

```
4 12 1 5 13 9 19 11 34 54
```

# Problem 13.2

Write a program to copy the contents of a 5-element integer array into another array in reverse order.

# Program

```
/* Program to copy one array into another in reverse order */
# include <stdio.h>
int main( )
{
    int arr1[ 5 ], arr2[ 5 ], i, j ;
    printf( "\nEnter 5 elements of array.\n" ) ;
    for ( i = 0 ; i < 4 ; ++i )
        scanf( "%d", &arr1[ i ] ) ;
    for ( i = 0, j = 4 ; i < 4 ; ++i, j-- )
        arr2[ j ] = arr1[ i ] ;
    printf( "\nElements in reverse order.\n" ) ;
    for ( i = 0 ; i < 4 ; ++i )
        printf( "%d", arr2[ i ] ) ;
    return 0 ;
}
```

# Output

```
Enter 5 elements of array:
10 20 30 40 50
Elements in reverse order:
50 40 30 20 10
```

# Problem 13.3

An array contains 10 integers. Receive the number to be searched in the array as input. Write a program to search this number in the array and display the number of times it occurs in the array.