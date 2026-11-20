```
(c) # include <stdio.h>
int main( )
{
    int x = 10, y = 20 ;
    if ( x > 2 && y <= 50 )
    printf ( "%d\n", x ) ;
    return 0 ;
}
```

```
(d) # include <stdio.h>
int main( )
{
    int x = 2 ;
    if ( x == 2 && x != 0 ) ;
    printf ( "Hello\n" ) ;
    else
    printf ( "Bye\n" ) ;
    return 0 ;
}
```

```
(e) # include <stdio.h>
int main( )
{
    int j = 65 ;
    printf ( "j >= 65 ? %d : %c\n", j ) ;
    return 0 ;
}
```

```
(f) # include <stdio.h>
int main( )
{
    int i = 10, j ;
    i >= 5 ? j = 10 : j = 15 ;
    printf ( "%d %d\n", i, j ) ;
    return 0 ;
}
```

```
(g) # include <stdio.h>
int main( )
{
    int a = 5, b = 6 ;
    ( a = b ? printf ( "%d\n", a ) ) ;
```