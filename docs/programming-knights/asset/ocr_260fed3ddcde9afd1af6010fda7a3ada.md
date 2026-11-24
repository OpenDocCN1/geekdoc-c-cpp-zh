simply to illustrate the use of strcpy in swapping two string variables. Here is the adjusted example:

```
#include <stdio.h>
#include <string.h>

int main() {
    char word1[20], word2[20], temp[20];

    printf("Enter the first word.\n");
    scanf("%s", word1);
    printf("Enter the second word.\n");
    scanf("%s", word2);

    if (strcmp(word1, word2) > 0) {
        strcpy(temp, word1);
        strcpy(word1, word2);
        strcpy(word2, temp);
    }

    printf("The strings in order are %s and %s.\n", word1,
           word2);

    return 0;
}
```

# strcat

To concatenate two strings together (stick together), the strcat function is used. For example, the concatenation of the strings "hello" and "world" produces the string "helloworld". The specification for the strcat function is as follows:

```
// Concatenates s2 to s1 and stores the result in s1. A pointer
// to s1 is returned.
char *strcat(char *s1, const char *s2);
```

This is another function where the return value is rarely used. The reason for this is that the change has already been made to the string s1, so this "new" string is available in the function that called strcat. Thus, most times, this function is called on a line by itself. Secondly, the const in front of s2 indicates that the second parameter won't be changed by the function.

One important issue is that concatenation ADDS characters to the original string in s1. It's important that the original array for the string s1 has enough extra room to handle all the extra characters from s2. C won't check this. Thus, it's the