# 6.7.5 strcmpi Function

**Role:** The strcmpi function compares two strings without case sensitivity. The suffix character 'i' in strcmpi stands for ignore case.

**Inputs:** Two strings str1 and str2 that are to be compared, in the form of string literal constants or character arrays or character pointers to the memory locations in which str1 and str2 are stored.

**Output:** The strcmpi function performs a comparison of strings str1 and str2 without case sensitivity. It returns the ASCII difference of the first different corresponding characters or zero if none of the corresponding characters in both the strings are different.

**Usage:** The code snippets in Program 6-24 illustrate the use of the strcmpi function and the development of the strcmpi functionality.

| Line | Prog 6-24.a Using library function | Prog 6-24.b Using user-defined function | Output window |
| :--- | :--- | :--- | :--- |
| 1 | //Comparing two strings without #case sensitivity | //Comparing two strings without #case sensitivity | Enter string 1: HELLO |
| 2 | #include<stdio.h> | #include<stdio.h> | Enter string 2: hello |
| 3 | #include<string.h> | int mystrcmpi(const char *s1, const char *s2); | Strings are equal |
| 4 | #include<string.h> | main() | Output window |
| 5 | main() | { | (second execution) |
| 6 | { | char str1[20],str2[20]; | Enter string 1: Hello |
| 7 | char str1[20],str2[20]; | int res; | Enter string 2: Hi |
| 8 | int res; | puts("Enter string 1:"); | Strings are not equal |
| 9 | puts("Enter string 1:"); | gets(str1); | Output window |
| 10 | gets(str1); | puts("Enter string 2:"); | (third execution) |
| 11 | puts("Enter string 2:"); | gets(str2); | Enter string 1: hello |
| 12 | gets(str2); | res=mystrcmpi(str1,str2); | Enter string 2: HELLO |
| 13 | res=strcmpi(str1,str2); | if(res==0) | Strings are equal |
| 14 | if(res==0) | puts("Strings are equal"); | Remarks: |
| 15 | puts("Strings are equal"); | else | • The difference between the ASCII values of lowercase letters and their uppercase counterparts is 32 |
| 16 | else | puts("Strings are not equal"); | • For example, 'a' has an ASCII value of 97 while 'A' has an ASCII value of 65 |
| 17 | puts("Strings are not equal"); | } | |
| 18 | } | int mystrcmpi(const char *s1, const char *s2) | |
| 19 | | { | |
| 20 | | int i=0; | |
| 21 | | while(((s1[i]>='A' || s1[i]<='Z') | |
| 22 | | while(((s1[i]=='s2[i])||(s1[i]-32)==s2[i])||(s1[i]+32)==s2[i])) | |
| 23 | | i++; | |
| 24 | | else | |
| 25 | | return(s1[i]-s2[i]); | |
| 26 | | } | |
| 27 | | return 0; | |
| 28 | | } | |