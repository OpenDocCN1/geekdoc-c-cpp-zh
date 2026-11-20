```
int main()
{
    printf ( "Learn C\n" ) ;
    display() ;
    return 0 ;
}
void display()
{
    printf ( "Followed by C++, C# and Java!\n" ) ;
    main() ;
}
```

```
(b) # include <stdio.h>
int check ( int ) ;
int main()
{
    int i = 45, c ;
    c = check ( i ) ;
    printf ( "%d\n", c ) ;
    return 0 ;
}
int check ( int ch )
{
    if ( ch >= 45 )
        return ( 100 ) ;
    else
        return ( 10 * 10 ) ;
}
```

```
(c) # include <stdio.h>
float circle ( int ) ;
int main()
{
    float area ;
    int radius = 1 ;
    area = circle ( radius ) ;
    printf ( "%f\n", area ) ;
    return 0 ;
}
float circle ( int r )
{
    float a ;
```