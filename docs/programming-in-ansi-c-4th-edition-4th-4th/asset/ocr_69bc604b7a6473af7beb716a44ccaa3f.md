```
Program
main( )
{
 char string1[80], string2[80];
 int i;
 printf("Enter a string \n");
 printf("?\n");
 scanf("%s", string2);
 for( i = 0 ; string2[i] != '\0'; i++)
 string1[i] = string2[i];
 string1[i] = '\0';
 printf("\n");
 printf("%s\n", string1);
 printf("Number of Characters = %d\n", i );
}
```

Output
Enter a string
?Manchester
Manchester
Number of characters = 10
Enter a string
?Westminster
Westminster
Number of characters = 11

Fig. 8.3 Copying one string into another

# 8.4 WRITING STRINGS TO SCREEN

# Using printf Function

We have used extensively the printf function with %s format to print strings to the screen. The format %s can be used to display an array of characters that is terminated by the null character. For example, the statement

printf("%s", name); can be used to display the entire contents of the array name. We can also specify the precision with which the array is displayed. For instance, the specification

%10.4 indicates that the first four characters are to be printed in a field width of 10 columns

However, if we include the minus sign in the specification (e.g., %-10.4s), the string will be printed left-justified. The Example 8.4 illustrates the effect of various %s specifications.

example 8.4 Write a program to store the string "United Kingdom" in the array country and display the string under various format specifications.

The program and its output are shown in Fig. 8.4. The output illustrates the following features of the %s specifications.

+   1. When the field width is less than the length of the string, the entire string is printed.
+   2. The integer value on the right side of the decimal point specifies the number of characters to be printed.
+   3. When the number of characters to be printed is specified as zero, nothing is printed.
+   4. The minus sign in the specification causes the string to be printed left-justified.
+   5. The specification % .ns prints the first n characters of the string.

```
Program
main( )
{
 char country[15] = "United Kingdom";
 printf(" \n");
 printf("*%123456789012345*\n");
 printf("* --- \n");
 printf("%15s\n", country);
 printf("%-15s\n", country);
 printf("%4.5s\n", country);
 printf("%-4.5s\n", country);
 printf("%4.15s\n", country);
 printf("%-4.15s\n", country);
 printf("%s\n", country);
 printf("%-s\n", country);
 printf("%-------\n");
}
```

Output
*123456789012345*
---------------
United Kingdom
United Kingdom
United
United
Uni
United Kingdom
---------------

Fig. 8.4 Writing strings using %s format