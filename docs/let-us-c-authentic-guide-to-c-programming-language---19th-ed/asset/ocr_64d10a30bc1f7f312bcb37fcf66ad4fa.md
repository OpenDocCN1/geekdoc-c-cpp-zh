Then subtract 9 from numbers that are larger than 10. Thus, we get:
8 3 2 6 1 5 9 4
Add them all up to get 38.
Add all the other digits (5, 7, 2, 4, 6, 8, 1, 9) to get 42.
Sum of 38 and 42 is 80. Since 80 is divisible by 10, the Credit Card number is valid.
Write a program that receives a Credit Card number and checks using the above rule whether the Credit Card number is valid.

![](bbox=[0.245, 0.385, 0.405, 0.405])

+   - Strings are character arrays ending with '\0'. '\0' is called String Terminator
+   - Other arrays do not end with '\0'
+   - ASCII values : '0' = 48 '\0' = 0
+   - Ways to output strings :
+     char name[] = "Sanjay";
+     printf( "%s\n", name );
+     puts( name );
+   - Ways to input strings :
+     char name[ 30 ] ;
+     scanf( "%s", name );
+     gets( name );
+   - To receive multiword strings :
+     scanf( "%[^\n]s", name ); /* means accept everything except \n */
+     gets( name );
+   - Prefer scanf() for receiving name of city, gets() for receiving name and surname
+   - 3 = integer   3.0 = double
+     '3' = character   "3" = string ending with '\0'