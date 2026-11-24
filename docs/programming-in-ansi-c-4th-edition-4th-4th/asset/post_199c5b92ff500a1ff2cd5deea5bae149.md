
name[i+j+1] = ' ' ;
/* Copy last name into name */
for ( k = 0 ; last_name[k] != '\0' ; k++ )
    name[i+j+k] = last_name[k] ;
/* End name with a null character */
name[i+j+k+2] = '\0' ;
printf("%s\n", name) ;
printf("%s\n", name) ;
Output
VISWANATH PRA TAP SINGH.

Fig. 8.8 Concatenation of strings

## 8.7 COMPARISON OF TWO STRINGS

Once again, C does not permit the comparison of two strings directly. That is, the statements such as

```
if(name1 == name2)
    if(name == "ABC")
```

are not permitted. It is therefore necessary to compare the two strings to be tested, character by character. The comparison is done until there is a mismatch or one of the strings terminates into a null character, whichever occurs first. The following segment of a program illustrates this.

```
i=0;
while(str1[i] == str2[i] && str1[i] != '\0'
    && str2[i] != '\0')
    ++i;
if (str1[i] == '\0' && str2[i] == '\0')
    printf("strings are equal\n");
else
    printf("strings are not equal\n");
```

## 8.8 STRING-HANDLING FUNCTIONS

Fortunately, the C library supports a large number of string-handling functions that can be used to carry out many of the string manipulations discussed so far. Following are the most commonly used string-handling functions.

| Function | Action |
| :--- | :--- |
| strcat() | concatenates two strings |
| strcmp() | compares two strings |
| strcpy() | copies one string over another |
| strlen() | finds the length of a string |

We shall discuss briefly how each of these functions can be used in the processing of strings.

### strcat() Function

The strcat function joins two strings together. It takes the following form:

```
strcat(string1, string2);
```

string1 and string2 are character arrays. When the function strcat is executed, string2 is appended to string1. It does so by removing the null character at the end of string1 and placing string2 from there. The string at string2 remains unchanged. For example, consider the following three strings:

![](img/acff8e5ea467309778ced9af87769659_128_0.png)

Execution of the statement

```
strcat(part1, part2);
```

will result in:

![](img/acff8e5ea467309778ced9af87769659_128_1.png)

while the statement will result in:

![](img/acff8e5ea467309778ced9af87769659_128_2.png)

| 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| B | A | D | 10 | | | |

We must make sure that the size of string1 (to which string2 is appended) is large enough to accommodate the final string.

strcat function may also append a string constant to a string variable. The following is valid:

```
strcat(part1, "000");
```

C permits nesting of strcat functions. For example, the statement

```
strcat(strcat(string1, string2), string3);
```

is allowed and concatenates all the three strings together. The resultant string is stored in string1.

### strcmp() Function

The strcmp function compares two strings identified by the arguments and has a value 0 if they are equal. If they are not, it has the numeric difference between the first nonmatching characters in the strings. It takes the form:

```
strcmp(string1, string2);
```

string1 and string2 may be string variables or string constants. Examples are:

```
strcmp(name1, name2);
strcmp(name1, "John");
strcmp("Ram", "Ram");
```

Our major concern is to determine whether the strings are equal; if not, which is alphabetically above. The value of the mismatch is rarely important. For example, the statement

```
strcmp("their", "there");
```

will return a value of -9 which is the numeric difference between ASCII "i" and ASCII "r". That is, "i" minus "r" in ASCII code is -9. If the difference is negative, string1 is alphabetical above string2.

### strcpy() Function

The strcpy function works almost like a string-assignment operator. It takes the form:

```
strcpy(string1, string2);
```

and assigns the contents of string2 to string1. string2 may be a character array variable or a string constant. For example, the statement

```
strcpy(city, "DELHI");
```

will assign the string "DELHI" to the string variable city. Similarly, the statement

```
strcpy(city1, city2);
```

will assign the contents of the string variable city2 to the string variable city1. The size of the array city1 should be large enough to receive the contents of city2.

### strlen() Function

This function counts and returns the number of characters in a string. It takes the form

```
n = strlen(string);
```

Where n is an integer variable, which receives the value of the length of the string. The argument may be a string constant. The counting ends at the first null character.

Example 8.6 s1, s2, and s3 are three string variables. Write a program to read two string constants into s1 and s2 and compare whether they are equal or not. If they are not, join them together. Then copy the contents of s1 to the variables s3. At the end, the program should print the contents of all the three variables and their lengths.

The program is shown in Fig. 8.9. During the first run, the input strings are "New" and "York". These strings are compared by the statement

```
x = strcmp(s1, s2);
```

Since they are not equal, they are joined together and copied into s3 using the statement

```
strcpy(s3, s1);
```

The program outputs all the three strings with their lengths.

During the second run, the two strings s1 and s2 are equal, and therefore, they are not joined together. In this case all the three strings contain the same string constant "London".

```
Program
#include <string.h>
main()
{
    char s1[20], s2[20], s3[20];
    int x, l1, l2, l3;
    printf("\nEnter two string constants \n");
    printf("?");
    scanf("%s %s", s1, s2);
    /* comparing s1 and s2 */
    x = strcmp(s1, s2);
    if(x != 0)
        printf("\nStrings are not equal\n");
        strcat(s1, s2); /* joining s1 and s2 */
    else
        printf("\nStrings are equal\n");
    /*copying s1 to s3 */
    strcpy(s3, s1);
    /*finding length of strings */
    l1 = strlen(s1);
    l2 = strlen(s2);
    l3 = strlen(s3);
    /* output */
    printf("\ns1 = %s\t length = %d characters\n", s1, l1);
    printf("s2 = %s\t length = %d characters\n", s2, l2);
    printf("s3 = %s\t length = %d characters\n", s3, l3);
}
```

Output
Enter two string constants
? New York
Strings are not equal
s1 = New York   length = 7 characters
s2 = York       length = 4 characters
s3 = New York   length = 7 characters
Enter two string constants
? London, London
Strings are equal
s1 = London     length = 6 characters
s2 = London     length = 6 characters
s3 = London     length = 6 characters

Fig. 8.9 Illustration of string handling functions

### Other String Functions

The header file <string.h> contains many more string manipulation functions. They might be useful in certain situations.

### strncpy

In addition to the function strcpy that copies one string to another, we have another function strncpy that copies only the left-most n characters of the source string to the target string variable. This is a three-parameter function and is invoked as follows:

```
strncpy(s1, s2, 5);
```

This statement copies the first 5 characters of the source string s2 into the target string s1. Since the first 5 characters may not include the terminating null character, we have to place it explicitly in the 6th position of s2 as shown below:

```
s1[6] = '\0';
```

Now, the string s1 contains a proper string.

### strncmp

A variation of the function strcmp is the function strncmp. This function has three parameters as illustrated in the function call below:

```
strncmp (s1, s2, n);
```

This compares the left-most n characters of s1 to s2 and returns.

- (a) 0 if they are equal;
- (b) negative number, if s1 sub-string is less than s2; and
- (c) positive number, otherwise.

### strncat

This is another concatenation function that takes three parameters as shown below:

```
strcat (s1, s2, n);
```

This call will concatenate the left-most n characters of s2 to the end of s1. Example:

![](img/acff8e5ea467309778ced9af87769659_130_0.png)

After strcat (s1, s2, 4); execution:

![](img/acff8e5ea467309778ced9af87769659_130_1.png)

### strstr

It is a two-parameter function that can be used to locate a sub-string in a string. This takes the forms:

```
strstr (s1, s2);
strstr (s1, "ABC");
```

The function strstr searches the string s1 to see whether the string s2 is contained in s1. If yes, the function returns the position of the first occurrence of the sub-string. Otherwise, it returns a NULL pointer. Example:

```
if (strstr (s1, s2) == NULL)
    printf("\n(substring is not found)");
else
    printf("\n s2 is a substring of s1");
```

We also have functions to determine the existence of a character in a string. The function call

```
strchr(s1, 'm');
```

will locate the first occurrence of the character 'm' and the call

```
strrchr(s1, 'm');
```

will locate the last occurrence of the character 'm' in the string s1.
