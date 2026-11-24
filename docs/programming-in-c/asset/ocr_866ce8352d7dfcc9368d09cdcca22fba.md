The program works correctly. Thus, we can use the library function easily without writing a program for copying strings.

The library function is part of header file<string.h>. Therefore, some compilers may require us to include <string.h> in the program for using the function.

# FINDING STRING LENGTH

Many times we may need to find the length of a given string. Let us now write a program to find the length of a string.

```
/*Example E10x5
/*Finding Length of a string*/
#include<stdio.h>
int main()
{
 char str1[]="Shri Rama Jeyam";
 int length;
 for(length=0; str1[length]!='\0'; length++);
 printf("you Entered: ");
 puts(str1);
 printf("\nits Length=%d ", length);
}
```

Look at the program. Look at the following statement carefully.

```
for(Length=0; str1[length]!='\0'; length++);
```

The length of the string is computed in this statement only. In the first iteration of the for statement, str1 [0] will be compared with NULL ('\0'). Since it is not NULL, length will be incremented to 1. This continues till the last character of the string is compared. After that, we would have reached the end of the string or NULL. Hence, execution of the for loop will be terminated. The variable length will thus contain the actual length of the string. It is then printed. Thus, the program works correctly as the result below indicates.

| Result of Example E10x5 |
| :--- |
| you Entered: Shri Rama Jeyam |
| its Length= 15 |

Even for finding the length of the string there is a library function called strlen(). Let us use it and modify the above program. The modified program is given below:

```
/*Example E10x6
/*String length using library function strlen()*/
#include<stdio.h>
#include<string.h>
int main()
{
 char str1[]="Shri Rama Jeyam";
 printf("you Entered: ");
```