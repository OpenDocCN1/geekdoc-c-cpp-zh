```
main();
return 0;
}
```

```
(b) # include <stdio.h>
# include <stdlib.h>
int main()
{
int i = 0;
i++ ;
if ( i <= 5 )
{
printf ( "C adds wings to your thoughts\\n" ) ;
exit ( 0 ) ;
main() ;
}
return 0 ;
}
```

# [8] Attempt the following questions:

(a) A positive integer is entered through the keyboard, write a function to find the binary equivalent of this number:

+   (1) Without using recursion
+   (2) Using recursion

(b) Write a recursive function to obtain the sum of first 25 natural numbers.

(c) There are three pegs labeled A, B and C. Four disks are placed on peg A. The bottom-most disk is largest, and disks go on decreasing in size with the topmost disk being smallest. The objective of the game is to move the disks from peg A to peg C, using peg B as an auxiliary peg. The rules of the game are as follows:

+   (1) Only one disk may be moved at a time, and it must be the top disk on one of the pegs.
+   (2) A larger disk should never be placed on the top of a smaller disk.

Write a program to print out the sequence in which the disks should be moved such that all disks on peg A are finally transferred to peg C.