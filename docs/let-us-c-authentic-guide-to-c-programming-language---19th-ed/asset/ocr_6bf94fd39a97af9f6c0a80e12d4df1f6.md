```
```c
int c = 3 ;
switch ( c )
{
    case '3' :
        printf ( "You never win the silver prize\n" ) ;
        break ;
    case 3 :
        printf ( "You always lose the gold prize\n" ) ;
        break ;
    default :
        printf ( "Of course provided you win a prize\n" ) ;
}
return 0 ;
}```
```

```
```c
(c) #include <stdio.h>
int main( )
{
    int i = 3 ;
    switch ( i )
    {
        case 0 :
            printf ( "Customers are dicey\n" ) ;
        case 1 + 2 :
            printf ( "Markets are pricey\n" ) ;
        case 4 / 2 :
            printf ( "Investors are moody\n" ) ;
    }
    return 0 ;
}```
```

```
```c
(d) #include <stdio.h>
int main( )
{
    int k ;
    float j = 2.0 ;
    switch ( k = j + 1 )
    {
        case 3 :
            printf ( "Trapped\n" ) ;
            break ;
        default :
```
```