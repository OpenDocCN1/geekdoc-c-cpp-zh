| Label | Address | Value |
| :--- | :--- | :--- |
| i | 400–403 | 2 |
| j | 404–407 | ß I 2 3 |
| s[0] | 408 | 'S' |
| s[1] | 409 | 'u' |
| s[2] | 410 | ß 's' |
| s[3] | 411 | 'a' |
| s[4] | 412 | 'n' |
| s[5] | 413 | 0 |
| s[6] | 414 | |
| s[7] | 415 | |
| t[0] | 416 | 's' |
| t[1] | 417 | 'a' |
| t[2] | 418 | 'n' |
| t[3] | 419 | 0 |

In this example, we make use of another string library function (strlen()) to accomplish the task. It is common to see library functions that make use of other functions (or even other libraries). We will look at this principle in Chapter 8 when we examine libraries in general. In this example, we also had to explicitly add the ‘\0’ character at the end of the result so that the string remains valid for further processing.

The same calculation can be performed by calling the strcat() function:

```
strcat(s, t);
```

The original string comes first in the argument list; the addendum string comes second. The result is placed in the original string variable.

# 3.3.5 String Print: sprintf()

The sprintf() function works just like the printf() function, except that the output “prints” into a string variable. This can be useful for converting numeric data types into ASCII text, or for creating long strings from multiple components.

For example:

```
char a[24];
float f;
int i;
```