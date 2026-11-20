# More Operators

There are several operators that are frequently used with while. To illustrate their use, let us consider a problem wherein numbers from 1 to 10 are to be printed on the screen. The program for performing this task can be written using while in following different ways:

+   (a) # include <stdio.h>
+   int main()
+   {
+   int i = 1 ;
+   while ( i <= 10 )
+   {
+   printf ( "%d\n", i ) ;
+   i = i + 1 ;
+   }
+   return 0 ;
+   }

This is the most straight-forward way of printing numbers from 1 to 10.

+   (b) # include <stdio.h>
+   int main()
+   {
+   int i = 1 ;
+   while ( i <= 10 )
+   {
+   printf ( "%d\n", i ) ;
+   i++ ;
+   }
+   return 0 ;
+   }

Note that every time the statement i++ gets executed the increment operator ++ increments the value of i by 1. Similarly, to reduce the value of a variable by 1, a decrement operator -- is also available.

However, never use n+++ to increment the value of n by 2, since there doesn't exist an operator +++ in C.

+   (c) # include <stdio.h>