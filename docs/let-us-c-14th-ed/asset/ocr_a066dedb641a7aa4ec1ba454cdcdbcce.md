```
{
 int x = 4, y, z;
 y = -x;
 z = x--;
 printf ( "%%d %%d %%d\n", x, y, z );
 return 0;
}
```

+   (c) # include <stdio.h>
+   int main()
+   {
+    int x = 4, y = 3, z;
+    z = x-- - y;
+    printf ( "%%d %%d %%d\n", x, y, z );
+    return 0;
+   }

+   (d) # include <stdio.h>
+   int main()
+   {
+    while ( 'a' < 'b' )
+    printf ( "malayalam is a palindrome\n" );
+    return 0;
+   }

+   (e) # include <stdio.h>
+   int main()
+   {
+    int i ;
+    while ( i = 10 )
+    {
+    printf ( "%d\n", i );
+    i = i + 1 ;
+    }
+    return 0;
+   }

+   (f) # include <stdio.h>
+   int main()
+   {
+    float x = 1.1 ;
+    while ( x == 1.1 )
+    {