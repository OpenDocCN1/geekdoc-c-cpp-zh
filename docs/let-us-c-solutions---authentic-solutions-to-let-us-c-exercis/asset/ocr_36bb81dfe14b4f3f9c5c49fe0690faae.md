Get organised ! learn c !!

t

```
```c
# include <stdio.h>
int main()
{
    char s[ ] = "Borrowers of books spoil the symmetry of shelves" ;
    int i = 0 ;
    while ( s[ i ] != 0 )
    {
        printf ( "%c %c%c\n", s[ i ], *( s + i ) ) ;
        printf ( "%c %c%c\n", i[ s ], *( i + s ) ) ;
        i++ ;
    }
    return 0 ;
}
```
```

Output:

```
B B
B B
o o
O O
r r
r r
......
......
s s
S S
```

```
```c
# include <stdio.h>
int main()
{
    char str1[ ] = { 'H', 'e', 'l', 'l', 'o', '\0', 0 } ;
    char str2[ ] = "Hello" ;
    printf ( "%s\n%s", str1 ) ;
    printf ( "%s\n", str2 ) ;
    return 0 ;
}
```
```