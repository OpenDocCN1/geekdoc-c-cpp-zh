# Console Input/Output

[A] What will be the output of the following programs?

```
(a) # include <stdio.h>
# include <ctype.h>
int main()
{
    char ch ;
    ch = getchar() ;
    if ( islower ( ch ) )
    putchar ( toupper ( ch ) ) ;
    else
    putchar ( tolower ( ch ) ) ;
    return 0 ;
}

Input       Output:
a           A
Z           z
```

```
(b) # include <stdio.h>
int main()
{
    int i = 2 ;
    float f = 2.5367 ;
    char str[] = "Life is like that" ;
    printf ( "%4d\%1.3f\%14s\n", i, f, str ) ;
    return 0 ;
}
```