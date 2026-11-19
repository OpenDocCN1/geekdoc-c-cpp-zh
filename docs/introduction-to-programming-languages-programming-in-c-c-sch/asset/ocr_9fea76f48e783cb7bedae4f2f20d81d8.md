assigned to a pointer-based string variable, the string is a string literal and cannot be modified. If we try to modify it, we will encounter a runtime error. Thus, we commented out this statement so that we can continue to compile other statements.

Although we cannot modify a string initialized as a pointer-based string, we can modify the string if it is copied into an array. Statement 23 copies pointer-based string q2 into s1 and then we can modify the string in s1 in statements 24 and 25. Statement 26 prints the modified string.

Through this example, we explained the following aspects of a string in C/C++.

+   - We can use the array of characters to declare a string variable and initialize the string variable to a string literal. We can access (read and write) the characters in the string as array elements. We can assign the initial address of the array (string) to a pointer variable and use this pointer to access (read and write) the characters in the string.
+   - We can declare a string variable using a pointer to character type and initialize the string to a string literal. We can read the characters in the string, but we cannot modify the characters.
+   - We can copy a pointer-based string into an array and we can modify the characters in the array.

A multidimensional array is stored in memory as a sequence of its elements or a one-dimensional array and can be processed easily using a pointer. We start with an example of 2-D array of characters.

```
#include <stdio.h>
void main(void) {
    char *p = 0, ma[2][4]; // declare a 2x4 array of characters
    ma[0][0] = 'C'; ma[0][1] = 'a'; ma[0][2] = 'r'; ma[0][3] = 'B';
    ma[1][0] = 'i'; ma[1][1] = 'k'; ma[1][2] = 'e'; ma[1][3] = '\0';
    p = &ma[0][0];
    while (*p != 0) {
        printf("%c", *p);
        *p = *p+1;
        p++;
    }
    printf("\n");
    p = &ma[0][0];
    while (*p != 0) printf("%c", *p++);
}
```

![](bbox=[0.52, 0.55, 0.86, 0.655])

In the example above, a 2-D array is declared and initialized. We use pointer variable p to parse through each element, adding 1 to each element. The characters before the addition and after the addition are printed and the output of the program is shown in the screenshot.

We can further define 3-D arrays. The code below defines a 2-D array of strings. As a string is an array of characters, the array is in fact a 3-D array of characters.

As we initialize the 2-D array using string values, the null terminator is appended to the end of each string. To print these strings, we use character print, and thus use the 3-D array element ma[i][j][k] to print each character. We use ma[i][j][k] != '\0' as the termination condition of the inner-most for-loop. Another option is to use the string length operation strlen() in the condition for the inner-most for-loop: for (k=0; k < strlen(ma[i][j]); k++).