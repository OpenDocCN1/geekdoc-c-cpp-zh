```
switch ( i )
{
    case 121 :
        printf ( "I am in case 121 \n" ) ;
        break ;
    case 7 :
        printf ( "I am in case 7 \n" ) ;
        break ;
    case 22 :
        printf ( "I am in case 22 \n" ) ;
        break ;
    default :
        printf ( "I am in default \n" ) ;
}
return 0 ;
}
```

The output of this program would be:

```
I am in case 22
```

(b) You are also allowed to use char values in case and switch as shown in the following program:

```
# include <stdio.h>
int main( )
{
    char c = 'x' ;

    switch ( c )
    {
        case 'v' :
            printf ( "I am in case v \n" ) ;
            break ;
        case 'a' :
            printf ( "I am in case a \n" ) ;
            break ;
        case 'x' :
            printf ( "I am in case x \n" ) ;
            break ;
        default :
```