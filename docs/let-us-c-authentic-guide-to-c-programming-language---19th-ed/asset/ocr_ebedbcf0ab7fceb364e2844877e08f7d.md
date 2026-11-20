```
```c
return 0;
}
```
```

```
```c
(b) # include <stdio.h>
int main()
{
    char s[] = "Get organized! Learn C!!";
    printf ( "%s\n", &s [ 2 ] );
    printf ( "%s\n", s );
    printf ( "%s\n", &s );
    printf ( "%c\n", s [ 2 ] );
    return 0;
}
```
```

```
```c
(c) # include <stdio.h>
int main()
{
    char s[] = "Borrowers of books spoil the symmetry of shelves";
    int i = 0;
    while ( s [ i ] != 0 )
    {
        printf ( "%c%c\n", s [ i ], *( s + i ) );
        printf ( "%c%c\n", s [ i ], *( i + s ) );
        i++;
    }
    return 0;
}
```
```

```
```c
(d) # include <stdio.h>
int main()
{
    char str1[] = { 'H', 'e', 'l', 'l', 'o', '\0' };
    char str2[] = "Hello";
    printf ( "%s\n", str1 );
    printf ( "%s\n", str2 );
    return 0;
}
```
```

```
```c
(e) # include <stdio.h>
int main()
{
    printf ( 5 + "Good Morning " );
    printf ( "%c\n", "abcdefgh" [ 4 ] );
}
```
```