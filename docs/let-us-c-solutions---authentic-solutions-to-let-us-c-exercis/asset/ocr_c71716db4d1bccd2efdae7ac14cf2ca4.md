# Dean of students affairs

```
(b) # include <stdio.h>
int main()
{
 int i = 4, j = -1, k = 0, w, x, y, z ;
 w = i || j || k ;
 x = i && j && k ;
 y = i || j && k ;
 z = i && j || k ;
 printf ( "w = %d x = %d y = %d z = %d\n", w, x, y, z ) ;
 return 0 ;
}
```

Output:

w = 1 x = 0 y = 1 z = 1

```
(c) # include <stdio.h>
int main()
{
 int x = 20, y = 40, z = 45 ;
 if ( x > y && x > z )
 printf ( "biest = %d\n", x ) ;
 else if ( y > x && y > z )
 printf ( "biggest = %d\n", y ) ;
 else if ( z > x && z > y )
 printf ( "biggest = %d\n", z ) ;
 return 0 ;
}
```

Output:

biggest = 45

```
(d) # include <stdio.h>
int main()
{
 int i = -4, j, num ;
 j = ( num < 0 ? 0 : num * num ) ;
 printf ( "%d\n", j ) ;
 return 0 ;
}
```