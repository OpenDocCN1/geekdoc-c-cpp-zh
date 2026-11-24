```
{
char ch[15] = {'S', 'T', 'R', 'A', 'W', 'B', 'E', 'R', 'R', 'Y', '\0'};
char ch2[15] = "STRAWBERRY";
printf("Char Array Value is : %s\n", ch);
printf("String Literal Value is : %s\n", ch2);
return 0;
}
```

# Output

```
Char Array Value is: STRAWBERRY
String Literal Value is: STRAWBERRY
```

# 3.2.3 Traversing String

Traversing the string is one of the most important aspects in any of the programming languages. We may need to manipulate a very large text which can be done by traversing the text. Traversing string is somewhat different from the traversing an integer array. We need to know the length of the array to traverse an integer array, whereas we may use the null character in the case of string to identify the end the string and terminate the loop.

Hence, there are two ways to traverse a string.

+   a) By using the length of string
+   b) By using the null character.

Let's discuss each one of them.

# a) Using the length of string

# Example 6: C program for counting the number of vowels in a string.

```
#include<stdio.h>
int main ()
{
char s[11] = "haieveryone";
int i = 0;
int count = 0;
while(i<11)
{
if(s[i]=='a' || s[i] == 'e' || s[i] == 'i' || s[i] == 'u' || s[i] == 'o')
{
count ++;
```