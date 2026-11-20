(d) In the following statements the first three are definitions, whereas the last one is a declaration.

```
auto int i ; static int j ; register int k ; extern int l ;
```

When you have imbibed the stuff on storage classes presented in this chapter, do take a look at Chapter 24 for a more detailed explanation.

# Exercises

# [A] What will be the output of the following programs?

```
# include <stdio.h>
int i = 0;
void val();
int main()
{
    printf ( "main's i = %d\n", i ) ;
    i++ ;
    val () ;
    printf ( "main's i = %d\n", i ) ;
    val () ;
    return 0 ;
}
void val()
{
    i = 100 ;
    printf ( "val's i = %d\n", i ) ;
    i++ ;
}
```

```
# include <stdio.h>
int main()
{
    static int count = 5 ;
    printf ( "count = %d\n", count-- ) ;
    if ( count == 0 )
    {
        main() ;
    }
    return 0 ;
}
```