'3' = character   "3" = string ending with '\0'

+   - Standard way of processing a string :
+     ```c
+     char str[] = "Blah blah blah" ; char *p ;
+     p = str ;
+     while ( *p != '\0' )
+     {
+         /* process current character given by *p */
+         p++ ;
+     }
+     ```

+   - printf( "Hello") ; - passes base address of string to printf( )

+   - Useful string functions :
+     int l = strlen ( str ) ; /* returns length of string str */
+     strcpy ( target, source ) ; /* copies source string to target string*/
+     strcat ( target, source ) ; /* appends source at the end of target*/
+     int l = strcmp ( str1, str2 ) ; /* returns 0 if strings are equal,
+                                      nonzero if they are unequal */
+     strupr ( str ) ; /* converts string str to uppercase */
+     strlwr ( str ) ; /* converts string str to lowercase */
+     toupper ( ch ) ; /* converts character ch to uppercase */
+     tolower ( ch ) ; /* converts character ch to lowercase */

+   - #include <string.h> for prototypes of library string functions

+   - char p[] = "Nagpur" ;
+     p is a constant pointer to string
+     p cannot be changed
+     Nagpur can be changed

+   - char *p = "Nagpur" ;
+     p is a pointer to a constant string
+     p can be changed
+     Nagpur cannot be changed