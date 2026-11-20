```
```c
(d) # include <stdio.h>
int main()
{
    int i = 1 ;
    for ( ; i <= 10 ; )
    {
        printf ( "%d\n", i ) ;
        i = i + 1 ;
    }
    return 0 ;
}
```
```

Here, neither the initialization nor the incrementation is done in the for statement, but still the two semicolons are necessary.

```
```c
(e) # include <stdio.h>
int main()
{
    int i ;
    for ( i = 0 ; i++ < 10 ; )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```
```

Here, the comparison as well as the incrementation is done through the same expression, i++ < 10. Since the ++ operator comes after i, comparison is done first, followed by incrementation. Note that it is necessary to initialize i to 0.

```
```c
(f) # include <stdio.h>
int main()
{
    int i ;
    for ( i = 0 ; ++i <= 10 ; )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```
```

Here again, both, the comparison and the incrementation are done through the same expression, ++i <= 10. Since ++ precedes i firstly incrementation is done, followed by comparison. Note that it is necessary to initialize i to 0.