# Summary

+   (a) A string is nothing but an array of characters terminated by '\0'.
+   (b) Being an array, all the characters of a string are stored in contiguous memory locations.
+   (c) Though scanf() can be used to receive multi-word strings, gets() can do the same job in a cleaner way.
+   (d) Both printf() and puts() can handle multi-word strings.
+   (e) Strings can be operated upon using several standard library functions like strlen(), strcpy(), strcat() and strcmp() which can manipulate strings.

# Exercise

[A] What will be the output of the following programs:

```
(a) # include <stdio.h>
int main()
{
 char c[2] = "A" ;
 printf( "%c%c", c[0] );
 printf( "%s%c", c );
 return 0 ;
}
```

```
(b) # include <stdio.h>
int main()
{
 char s[] = "Get organised! learn C!!" ;
 printf( "%s%c", &s[ 2 ] );
 printf( " %s%c", s ) ;
 printf( "%s%c", &s ) ;
 printf( "%c%c", s[ 2 ] );
 return 0 ;
}
```

```
(c) # include <stdio.h>
int main()
{
 char s[] = "No two viruses work similarly" ;
```