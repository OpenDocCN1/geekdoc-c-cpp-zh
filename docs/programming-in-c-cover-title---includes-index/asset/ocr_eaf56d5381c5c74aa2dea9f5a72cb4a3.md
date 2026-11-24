| Line | Prog 6-1.c | Output window |
|---|---|---|
| 1 | //Memory requirement of string literal | Memory requirement of "xyz" is 4 bytes |
| 2 | #include<stdio.h> | Remarks: |
| 3 | main( | • Escape sequence \" is used to print double quotes |
| 4 | { | • The additional byte is required to store the terminating null character |
| 5 | printf("Memory requirement of \"xyz\" is %d bytes",sizeof("xyz")); | |
| 6 | } | |

Program 6-1 | A program to illustrate that the memory space required by a string literal constant is one more than the number of characters in it

7. The length of a string is defined as the number of characters present in it. The terminating null character is not counted while determining the length of a string. For example, the length of the string literal "xyz" is 3. The code snippet in Program 6-2 verifies this fact.

| Line | Prog 6-2.c | Output window |
|---|---|---|
| 1 | //Length of string literal | Length of string literal "xyz" is 3 characters |
| 2 | #include<stdio.h> | Remarks: |
| 3 | //string.h header file to be included for using string library functions | • The terminating null character is not counted while determining the length of a string |
| 4 | #include<string.h> | • strlen is a string library function that determines the length of a string |
| 5 | main( | • The prototype of the strlen function is present in the header file string.h |
| 6 | { | |
| 7 | printf("Length of string literal \"xyz\" is %d characters",strlen("xyz")); | |
| 8 | } | |

Program 6-2 | A program to find the length of a string

8. A string literal constant of zero length is known as an empty string. The empty string is written as "", i.e. no character enclosed within double quotes. Although an empty string is of zero length, it still takes 1 byte in the memory for the storage of a null character.

9. In C language, string type is not separately available, and character pointers are used to represent strings. Thus, the type of string literal (e.g. "xyz") is const char*. The constant pointer refers to the address of the first element of the string. The strings represented and interpreted in this way are known as C-style character strings. The code snippet in Program 6-3 illustrates that a string literal decomposes into a pointer (const char*) pointing to the first character of the string.

| Line | Prog 6-3.c | Output window |
|---|---|---|
| 1 | //C-style character strings are represented by const char* | The first character of string literal "xyz" is x |
| 2 | #include<stdio.h> | The second character of string literal "xyz" is y |
| 3 | main( | Remarks: |
| 4 | { | • The type of string literals is const char* |
| 5 | printf("The first character of string literal \"xyz\" is %c\n",*xyz); | • xyz refers to the address of the first element of the string, i.e. the address of x |
| 6 | printf("The second character of string literal \"xyz\" is %c\n",*(xyz+1)); | • Hence, dereferencing "xyz" outputs x |
| 7 | } | |

Program 6-3 | A program to illustrate that the string literal constant refers to the address of its first element