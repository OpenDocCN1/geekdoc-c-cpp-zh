```
int c, d ;
c = a % b ;
d = a / 2 ;
printf ( "%d\n", d ) ;
return 0 ;
}
```

Output:
Error. Mod ( % ) operator cannot be used on floats

```
# include <stdio.h>
int main( )
{
    printf ( "\n \n \n \n \n" ) ;
    printf ( "nn /n nn /n" ) ;
    return 0 ;
}
```

Output:
nn

nn
nn /n nn /n

```
# include <stdio.h>
int main( )
{
    int a, b ;
    printf ( "Enter values of a and b" ) ;
    scanf ( " %d %d ", &a, &b ) ;
    printf ( "a = %d b = %d", a, b ) ;
    return 0 ;
}
```

Output:
Since spaces are given after and before double quotes in **scanf()** we must supply a space, then two numbers and again a space followed by enter. The **printf()** would then output the two number that you enter.