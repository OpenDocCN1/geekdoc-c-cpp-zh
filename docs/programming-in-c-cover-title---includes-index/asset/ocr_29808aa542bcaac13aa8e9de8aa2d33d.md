# 6.7.17 strnset Function

Role: The strnset function sets the first n characters in a string to a specific character.
Inputs: A string, a character and an integer value n.
Output: The strnset function sets the first n characters in a string to the given character and returns a pointer to the string.
Usage: The code snippets in Program 6-36 illustrate the use of the strnset function and the development of the strset functionality

| Line | Prog 6-36a.c Using library function | Prog 6-36b.c Using user-defined function | Output window |
|---|---|---|---|
| 1 | //Setting the first n characters of a string | //Setting the first n characters of a | Enter the string: |
| 2 | //to a specific character | //to a specific character | Hello Readers!! |
| 3 | #include<stdio.h> | #include<stdio.h> | Enter the character: |
| 4 | #include<string.h> | char* mystrset(char* s, int ch, int n) | X |
| 5 | main() | main() | Enter the value of n: |
| 6 | { | { | 6 |
| 7 | char str[20], ch; | char str[20], ch; | Before using strnset(), string is: |
| 8 | int n; | int n; | Hello Readers!! |
| 9 | puts("Enter the string:"); | puts("Enter the string:"); | After using strnset(), string is: |
| 10 | gets(str); | gets(str); | XXXXXXReaders!! |
| 11 | puts("Enter the character:"); | puts("Enter the character:"); | |
| 12 | scanf("%c",&ch); | scanf("%c",&ch); | |
| 13 | puts("Enter the value of n:"); | puts("Enter the value of n:"); | |
| 14 | scanf("%d",&n); | scanf("%d",&n); | |
| 15 | puts("Before using strnset(), string is:"); | puts("Before using strnset(), string is:"); | |
| 16 | puts(str); | puts(str); | |
| 17 | strnset(str,ch,n); | mystrset(str,ch,n); | |
| 18 | puts("After using strnset(), string is:"); | puts("After using strnset(), string is:"); | |
| 19 | puts(str); | puts(str); | |
| 20 | } | } | |
| 21 | | char* mystrset(char* s, int ch, int n) | |
| 22 | | { | |
| 23 | | int i=0; | |
| 24 | | while(s[i]!='\0' && i< n) | |
| 25 | | { | |
| 26 | | s[i]=ch; | |
| 27 | | i++; | |
| 28 | | } | |
| 29 | | return s; | |
| 30 | | } | |
| 31 | | | |

Program 6-36 | A program that sets the first n characters of a string to a specific character (a) using a library function and (b) using a user-defined function

# 6.8 List of Strings

In the previous sections, we have seen how to store the strings in character arrays and the functions that can be used to manipulate them. However, real-time applications often require