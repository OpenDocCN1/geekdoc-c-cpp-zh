```
```c
(f) # include <stdio.h>
int main( )
{
    char text ;
    sprintf ( text, "%4d\t%2.2f\n%s", 12, 3.452, "Merry Go Round" ) ;
    printf ( "%s\n", text ) ;
    return 0 ;
}
```
```

```
```c
(g) # include <stdio.h>
int main( )
{
    char buffer[ 50 ] ;
    int no = 97 ;
    double val = 2.34174 ;
    char name[ 10 ] = "Shweta" ;

    sprintf ( buffer, "%d %f %s", no, val, name ) ;
    printf ( "%s\n", buffer ) ;
    sscanf ( buffer, "%4d %2.2lf %s", &no, &val, name ) ;
    printf ( "%s\n", buffer ) ;
    printf ( "%d %f %s\n", no, val, name ) ;
    return 0 ;
}
```
```

# [C] Answer the following:

(a) To receive the string "We have got the guts, you get the glory!" in an array **char str[ 100 ]** which of the following functions would you use?

+   1. scanf ( "%s", str ) ;
+   2. gets ( str ) ;
+   3. getche ( str ) ;
+   4. fgetchar ( str ) ;

(b) Which function would you use if a single key were to be received through the keyboard?

+   1. scanf( )
+   2. gets( )
+   3. getche( )
+   4. getchar( )

(c) If an integer is to be entered through the keyboard, which function would you use?