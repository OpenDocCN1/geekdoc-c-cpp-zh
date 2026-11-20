```
return 0;
}
```

```
(f) #include <stdio.h>
int main()
{
 printf( "%d %d %d\n", sizeof( '3' ), sizeof( "3" ), sizeof( 3 ) );
 return 0;
}
```

# [B] Fill in the blanks:

+   (a) "A" is a ________ whereas 'A' is a ________.

+   (b) A string is terminated by a ________ character.

+   (c) The array char name [ 10 ] can consist of a maximum of ________ characters.

+   (d) The array elements are always stored in ________ memory locations.

# [C] Attempt the following questions:

+   (a) If the string "Alice in wonder land" is fed to the following scanf( ) statement, what will be the contents of arrays str1, str2, str3 and str4?
+   
+   scanf ( "%s%s%s%s", str1, str2, str3, str4 );

+   (b) To uniquely identify a book a 10-digit ISBN (International Standard Book Number) is used. The rightmost digit in ISBN is a checksum digit. This digit is determined from the other 9 digits using the condition that d1 + 2d2 + 3d3 + ... + 10d10 must be a multiple of 11 (where di denotes the i th digit from the right). The checksum digit d1 can be any value from 0 to 10: the ISBN convention is to use the value X to denote 10. Write a program that receives a 10-digit integer, computes the checksum, and reports whether the ISBN number is correct or not.

+   (c) A Credit Card number is usually a 16-digit number. A valid Credit card number would satisfy a rule explained below with the help of a dummy Credit Card number - 4567 1234 5678 9129. Start with the rightmost - 1 digit and multiply every other number by 2.
+   
+   4 5 6 7 1 2 3 4 5 6 7 8 9 1 2 9
+   8 12 2 6 10 14 18 4