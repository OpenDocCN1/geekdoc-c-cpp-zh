```
printf( "%c", *a ) ;
a++ ;
}
return 0 ;
}
```

```
# include <stdio.h>
int main()
{
    double dval ;
    scanf( "%f", &dval ) ;
    printf( "Double Value = %f\n", dval ) ;
    return 0 ;
}
```

```
# include <stdio.h>
int main()
{
    int ival ;
    scanf( "%d\n", &n ) ;
    printf( "Integer Value = %d\n", ival ) ;
    return 0 ;
}
```

```
# include <stdio.h>
int main()
{
    char *mess[ 5 ] ;
    int i ;
    for ( i = 0 ; i < 5 ; i++ )
        scanf( "%s", mess[ i ] ) ;
    return 0 ;
}
```

```
# include <stdio.h>
int main()
{
    int dd, mm, yy ;
    printf( "Enter day, month and year\n" ) ;
    scanf( "%d%d*c%d%*c%d", &dd, &mm, &yy ) ;
    printf( "The date is: %d- %d- %d\n", dd, mm, yy ) ;
    return 0 ;
}
```