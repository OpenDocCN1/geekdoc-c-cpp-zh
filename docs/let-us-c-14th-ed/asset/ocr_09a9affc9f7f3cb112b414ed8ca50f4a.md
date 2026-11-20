itself might be another pointer. Thus, we now have a pointer that contains another pointer's address. The following example should make this point clear:

```
# include <stdio.h>
int main()
{
 int i = 3, *j, **k,

 j = &i ;
 k = &j ;
 printf ("Address of i = %u\n", &i ) ;
 printf ("Address of i = %u\n", j ) ;
 printf ("Address of i = %u\n", *k ) ;
 printf ("Address of j = %u\n", &j ) ;
 printf ("Address of j = %u\n", k ) ;
 printf ("Address of k = %u\n", &k ) ;
 printf ("Value of k = %u\n", k) ;
 printf ("Value of j = %u\n", j) ;
 printf ("Value of k = %u\n", k) ;
 printf ("Value of i = %d\n", i ) ;
 printf ("Value of i = %d\n", * ( &i ) ) ;
 printf ("Value of i = %d\n", *j) ;
 printf ("Value of i = %d\n", **k) ;
 return 0 ;
}
```

The output of the above program would be:

```
Address of i = 65524
Address of i = 65524
Address of i = 65524
Address of j = 65522
Address of j = 65522
Address of k = 65520
Value of j = 65524
Value of k = 65522
Value of i = 3
Value of i = 3
Value of i = 3
Value of i = 3
```