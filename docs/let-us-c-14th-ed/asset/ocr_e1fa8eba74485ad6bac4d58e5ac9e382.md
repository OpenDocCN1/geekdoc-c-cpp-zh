```
# include <stdio.h>
int char mixed[ 100 ];
int main()
{
    int a[ 10 ], i;
    for ( i = 1 ; i <= 10 ; i++ )
    {
        scanf ( "%d", a [ i ] );
        printf ( "%d\n", a [ i ] );
    }
    return 0 ;
}
```

```
(b) # include <stdio.h>
int main()
{
    int size ;
    scanf ( "%d", &size ) ;
    int arr[ size ] ;
    for ( i = 1 ; i <= size ; i++ )
    {
        scanf ( "%d", &arr[ i ] ) ;
        printf ( "%d\n", arr[ i ] ) ;
    }
    return 0 ;
}
```

```
(c) # include <stdio.h>
int main()
{
    int i, a = 2, b = 3 ;
    int arr[ 2 + 3 ] ;
    for ( i = 0 ; i < a+b ; i++ )
    {
        scanf ( "%d", &arr[ i ] ) ;
        printf ( "%d\n", arr[ i ] ) ;
    }
    return 0 ;
}
```

# [C] Answer the following:

+   (a) An array is a collection of: