
(or the address of the first element of the array). In some C compilers, you can use either `&s1` or `s1` to obtain the address of array `s1`. However, in C++, you can use the array name only to obtain the address of the array. Please also note that `temp = s1;` is same as `temp = &s1[0];` because `s1[0]` is a simple variable of character type, not an array (see the use in statement 14). In the next part of the for-loop, we use `temp < s1+strlen(s1);` to test if the value (address) of `temp` is less than the initial address of `s1` plus the length of `s1`. And then we increment `temp` in the next part.

In statement 12, we do `'*temp += 1;'`, which means we increment the value pointed to by the pointer variable `temp`. The statement is the same as `(*temp)++`, but not the same as `*(temp++)`, which increments the pointer value, instead of the pointed value. Please note that `**temp++` is the same as `*(temp++)`, because the unary operators `*` and `++` operate at the same precedence level. However, they associate from RIGHT to LEFT! Therefore, in `**temp++`, `temp` associates with `++` before `*`, and hence `*(temp++)` gets evaluated as `**temp++`.

Statement 13 will print the string in which every character is changed to the next character in the ASCII code. For example, `s` is changed to `t`, `h` is changed to `i`, `i` is changed to `j`, etc.

Statement 14 is equivalent to statement 11, and statement 12 is equivalent to statement 13 in structure, and it reverses (decrypts) the encryption in statement 12. Statement 16 prints the decrypted string that is same as the string before encryption.

We have discussed array-based strings so far, and now we turn to discuss pointer-based strings.

In statement 17, we try to do what we did in statement 6: string-copy `p2` to `s2`. However, the attempt will cause a compilation error. Thus, we commented the statement out so that we can continue with the other statements. The reason for this compilation error is that `s2` is a pointer variable and there is no memory allocated for a string. In the declaration in line 2, `char ... *s2=0;` means that `s2` is declared as a pointer variable to char and the pointer is initialized to 0. It does not mean that the pointer is initialized to the address of the string "0". However, should we use `char ... *s2="0";`, it does mean that the pointer is initialized to the address of string "0".

In statement 18, we assign `q2` to `s2`. We assign the value of `q2` (a pointer value) to pointer `s2`. Both pointers point to the same string. Here only pointer manipulation is involved. No string duplication is performed, as shown in Figure 2.12.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_79_0.png)

Figure 2.12. Both pointers q2 and s2 point to the same string.

Statement 19 prints the string pointed to by `s2` and its length. Statement 20 does not print the size of the string; instead, it prints the size of the pointer variable, which is 4 bytes (same as the size of an integer).

Statement 21 is similar to statements 11 and 14. Statement 22 tries to modify the character pointed to by `temp`, as we did in statements 12 and 15. However, we will have a runtime error. In C/C++, if a string is assigned to a pointer-based string variable, the string is a string literal and cannot be modified. If we try to modify it, we will encounter a runtime error. Thus, we commented out this statement so that we can continue to compile other statements.

Although we cannot modify a string initialized as a pointer-based string, we can modify the string if it is copied into an array. Statement 23 copies pointer-based string q2 into s1 and then we can modify the string in s1 in statements 24 and 25. Statement 26 prints the modified string.

Through this example, we explained the following aspects of a string in C/C++.

- We can use the array of characters to declare a string variable and initialize the string variable to a string literal. We can access (read and write) the characters in the string as array elements. We can assign the initial address of the array (string) to a pointer variable and use this pointer to access (read and write) the characters in the string.
- We can declare a string variable using a pointer to character type and initialize the string to a string literal. We can read the characters in the string, but we cannot modify the characters.
- We can copy a pointer-based string into an array and we can modify the characters in the array.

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

![](img/2d62ff58ee858b9744f03ead2bbceaf2_80_0.png)

In the example above, a 2-D array is declared and initialized. We use pointer variable p to parse through each element, adding 1 to each element. The characters before the addition and after the addition are printed and the output of the program is shown in the screenshot.

We can further define 3-D arrays. The code below defines a 2-D array of strings. As a string is an array of characters, the array is in fact a 3-D array of characters.

As we initialize the 2-D array using string values, the null terminator is appended to the end of each string. To print these strings, we use character print, and thus use the 3-D array element ma[i][j][k] to print each character. We use ma[i][j][k] != '\0' as the termination condition of the inner-most for-loop. Another option is to use the string length operation strlen() in the condition for the inner-most for-loop: for (k=0; k < strlen(ma[i][j]); k++).

```
#include <stdio.h>
void main() {
    char *ma[2][4] = {{"Car", "Bike", "Boat", "Plane"},
                      {"Horse", "Cow", "Dog", "Cat"}};
    int i=0, j=0, k=0;
    for (i=0; i<2; i++) {
        for (j=0; j<4; j++) {
            for (k=0; ma[i][j][k]!='\0'; k++)
                printf("%c", ma[i][j][k]);
            printf("\n");
        }
        printf("\n");
    }
}
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_81_0.png)

We can also use pointer operations to access the 3-D array, in which we obtain the address of each string through the operation char *p = ma[i][j], and then print each string, as shown in the following code.

```
#include <stdio.h>
void main() {
    char *ma[2][4] = {{"Car", "Bike", "Boat", "Plane"},
                      {"Horse", "Cow", "Dog", "Cat"}};
    int i = 0, j = 0, k = 0;
    char *p = 0;
    for (i = 0; i<2; i++) {
        for (j = 0; j<4; j++) {
            p = ma[i][j]; // Do not use &ma[i][j]
            printf("%s\n", p); // print string
            while (*p!=0)
                printf("%c", *p++); // print char
            printf("\n");
        }
    }
    printf("\n");
}
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_81_1.png)

Each word is printed twice, because we used two different ways to print the words. First, we printed the entire word as a string, and then we printed each character of a string in a while loop. Notice that we use p = ma[i][j]; instead of p = &ma[i][j]; because the element of the 2-D array is an array of character, and the array name is the initial address of the array.

In C++, you can use all the C functions for string processing. However, a C++ library <string> is added to allow string declaration and processing without explicitly declaring an array of characters. The following code shows an example of using the string library.

```
#include <iostream>
#include <string> // This is the library for C++ string operations
using namespace std;
```
