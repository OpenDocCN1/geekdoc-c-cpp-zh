a null terminator. When storing a string of n characters, the array needs space for n + 1 characters. The additional character is used to store the terminating '\0'. For example, to store the string "Hello" (5 characters), we need to create an array of 6 elements:

```
char arr[6];            // create an array with 6 characters
arr[0] = 'H';
arr[1] = 'e';
arr[2] = 'l';
arr[3] = 'l';
arr[4] = 'o';
arr[5] = '\0';          // remember to add '\0'
```

Forgetting the null terminator '\0' is a common mistake. The null terminator is important because it indicates the end of the string. In the earlier examples, arr3 and arr4 were two arrays; arr3 had 8 elements and arr4 had 10 elements. However, if they are treated as strings, the length of each is only 6. The null terminator is not counted at part of the length. C provides a function strlen for calculating the length of strings. Before calling strlen, the program needs to include the file string.h because strlen and many string-related functions are declared in string.h.

```
// CH06:strlen.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, char ** argv)
{
   char str1[] = { 'T', 'h', 'i', 's', ' ', 'i', 's', ' ', 'n', 'v', 't'};
   char str2[] = { 'T', 'h', 'i', 's', ' ', 'i', 's', ' ', 's', 't', 'r', '\0'};
   char str3[] = { '2', 'n', 'd', ' ', 's', 't', 'r', '\0', 'M'};
   char str4[] = { 'C', ' ', 'i', 's', ' ', 'f', 'u', 'n', '-', '\0', 'i', 's', '8', 'k'};
   char str5[6];

   int len3, len4, len5;

   str5[0] = 'H';
   str5[1] = 'e';
   str5[2] = 'l';
   str5[3] = 'l';
   str5[4] = 'o';
   str5[5] = '\0';

   len3 = strlen(str3);
   len4 = strlen(str4);
   len5 = strlen(str5);

   printf("len3 = %d,len4 = %d,len5 = %d\n",len3,len4,len5);

   return EXIT_SUCCESS;
}
```

The output for this program is

```
len3 = 6, len4 = 6, len5 = 5
```