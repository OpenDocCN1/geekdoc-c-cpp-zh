# String Length function

Write a C function to find the length of the char array, string passed as argument.

# Example 14.28:

```
1. int myStrlen(char* src)
2. {
3.     int length=0;
4.     while(*src!='\0')
5.     {
6.         length++;
7.     }
8.     return length;
16. }
```

# String Concatenate function

Write a c function to concatenate two strings. Assuming that first string has enough space for the second string.

# Example 14.29:

```
1. char* strcat(char* s1, char* s2)
2. {
3.     char* ptr=s1;
4.     while(*s1++);
5.     while(*s2!='\0')
6.     *s1++=*s2++;
7.     return ptr;
8. }
```

# Reverse String

# Example 14.30: Reverse all the characters of a string.

```
void reverseString(char *a,int lower,int upper)
{
```