```
int main()
{
    char ch = 200 ;
    printf( "%d\n", ch ) ;
    return 0 ;
}
```

```
(c) # include <stdio.h>
int main()
{
    long float a = 25.345e454 ;
    unsigned double b = 25 ;
    printf( "%%if %d\n", a, b ) ;
    return 0 ;
}
```

```
(d) # include <stdio.h>
static int y ;
int main()
{
    static int z ;
    printf( "%%d %d\n", y, z ) ;
    return 0 ;
}
```

# [C] State whether the following statements are True or False:

+   (a) The value of an automatic storage class variable persists between various function invocations.

+   (b) If the CPU registers are not available, the register storage class variables are treated as static storage class variables.

+   (c) The register storage class variables cannot hold float values.

+   (d) If we try to use register storage class for a float variable the compiler will report an error message.

+   (e) The default value for automatic variable is zero.

+   (f) The life of static variable is till the control remains within the block in which it is defined.

+   (g) If a global variable is to be defined, then the extern keyword is necessary in its declaration.