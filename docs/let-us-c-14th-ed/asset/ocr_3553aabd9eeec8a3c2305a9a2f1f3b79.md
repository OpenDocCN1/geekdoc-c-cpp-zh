```
int main()
{
    int x = 20 ;
    {
        int x = 30 ;
        printf ( "%d\n", x ) ;
    }
    printf ( "%d\n", x ) ;
    return 0 ;
}
```

# [B] Point out the errors, if any, in the following programs:

```
# include <stdio.h>
int main()
{
    long num ;
    num = 2 ;
    printf ( "%d\n", num ) ;
    return 0 ;
}
```

```
# include <stdio.h>
int main()
{
    char ch = 200 ;
    printf ( "%d\n", ch ) ;
    return 0 ;
}
```

```
# include <stdio.h>
int main()
{
    unsigned a = 25 ;
    long unsigned b = 25l ;
    printf ( "%lu %u\n", a, b ) ;
    return 0 ;
}
```

```
# include <stdio.h>
int main()
{
```