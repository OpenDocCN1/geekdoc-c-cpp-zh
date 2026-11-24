| Line | Prog 6-29.a Using library function | Prog 6-29.b Using user-defined function | Output window |
| :--- | :--- | :--- | :--- |
| 11 | puts("Enter a character to be found:"); | puts("Enter a character to be found:"); | Enter a character to be found: |
| 12 | scanf("%c",&ch); | scanf("%c",&ch); | y |
| 13 | ptr=strrchr(sr,ch); | ptr=mystrchr(sr,ch); | Character not found |
| 14 | if(ptr==NULL) | if(ptr==NULL) | Remark: |
| 15 | puts("Character not found"); | puts("Character not found"); | • The terminating null character is also considered to be a part of the string |
| 16 | else | else | |
| 17 | printf("Located at the index %d",ptr-sr); | printf("Located at the index %d",ptr-sr); | |
| 18 | } | } | |
| 19 | | char* mystrchr(const char * s, int c) | |
| 20 | | { | |
| 21 | | int i=0; | |
| 22 | | while(s[i]!='\0') | |
| 23 | | { | |
| 24 | | if(s[i]==c) | |
| 25 | | return((char*)+i); | |
| 26 | | ++i; | |
| 27 | | } | |
| 28 | | return NULL; | |
| 29 | | } | |

Program 6-29 | A program that scans a string for the first occurrence of a given character (a) using a library function and (b) using a user-defined function

# 6.7.11 strrchr Function

Role: The strrchr function locates the last occurrence of a character in a given string.

Inputs: A string and a character to be found in the string. The string can be in the form of a character array or a character pointer or a string literal constant.

Output: The strrchr function scans the input string in the reverse direction, looking for a specific character. If the character is found, it returns a pointer to the first occurrence of the character in the given string. If the character is not found, it returns NULL.

Usage: The code snippets in Program 6-30 illustrate the use of the strrchr function and the development of the strrchr functionality.

| Line | Prog 6-30.a Using library function | Prog 6-30.b Using user-defined function | Output window |
| :--- | :--- | :--- | :--- |
| 1 | //Scans a string in the reverse direction | //Scans a string in the reverse direction | Enter a string: |
| 2 | //for the first occurrence of a given | //for the first occurrence of a given | Hello |
| 3 | //character | //character | Enter a character to be found: |
| 4 | #include<stdio.h> | #include<stdio.h> | o |
| 5 | #include<string.h> | char* mystrchr(const char * s, int c); | Located at the index 4 |
| 6 | main() | main() | |
| 7 | { | { | |
| 8 | char str[20], ch; | char str[20], ch; | |
| 9 | char *ptr; | char *ptr; | |
| 10 | puts("Enter a string:"); | puts("Enter a string:"); | |