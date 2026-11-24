| Line | PE 6-6.c | Output window |
|---|---|---|
| 16 | j+=4; | |
| 17 | } | |
| 18 | altshars()[i]='\0'; | |
| 19 | printf("Alternate characters of the string in reverse order are:\n"); | |
| 20 | puts(altshars); | |
| 21 | } | |

# Program 7 | Input a multi-word string and find out the number of words in the string

| Line | PE 6-7.c | Output window |
|---|---|---|
| 1 | //Number of words in a string | Enter a string: |
| 2 | #include<stdio.h> | A man should be educated enough to know that education alone is not enough |
| 3 | #include<string.h> | Number of words in the string are 14 |
| 4 | main() | |
| 5 | { | |
| 6 | char str[200]; | |
| 7 | int i=0,count=0; | |
| 8 | printf("Enter a string:\n"); | |
| 9 | gets(str); | |
| 10 | while(str[i]!='\0') | |
| 11 | { | |
| 12 | if(str[i]==' ') | |
| 13 | count++; | |
| 14 | i++; | |
| 15 | } | |
| 16 | printf("Number of words in the string are %d\n",count+1); | |
| 17 | } | |

# Program 8 | Input a string and check whether the given string is a palindrome or not

| Line | PE 6-8.c | Output window |
|---|---|---|
| 1 | //To check whether a given string is a palindrome or not | Enter a string: NITIN |
| 2 | #include<stdio.h> | The given string is a palindrome |
| 3 | #include<string.h> | Output window |
| 4 | main() | (second execution) |
| 5 | { | Enter a string: Hello |
| 6 | char str1[200],rev[200]; | The given string is not a palindrome |
| 7 | printf("Enter a string:\n"); | |
| 8 | gets(str); | |
| 9 | strcpy(rev,str); | |
| 10 | rev=strrev(rev); | |
| 11 | if(strcmp(str,rev)==0) | |
| 12 | printf("The given string is a palindrome"); | |
| 13 | else | |
| 14 | printf("The given string is not a palindrome"); | |
| 15 | } | |