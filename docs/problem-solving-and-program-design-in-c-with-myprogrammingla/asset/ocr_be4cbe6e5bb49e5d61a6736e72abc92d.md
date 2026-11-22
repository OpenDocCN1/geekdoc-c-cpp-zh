# NEW C CONSTRUCTS (continued)

| Statement | Effect |
|---|---|
| `char names[10][20];` | Allocates space for an array of ten strings, each of which has up to 19 characters plus the null character. |
| `char *weekdays[] = { "Mon", "Tue", "Wed", "Thu", "Fri" };` | Declares and initializes an array of pointers to five strings. |
| `char list[][20]` | Declares a function parameter that is an array of strings in which each string has up to 19 characters plus the null. |
| `char *strs[]` | Declares a function parameter that is an array of pointers to strings. |

# Calls to I/O and Conversion Functions

| Statement | Effect |
|---|---|
| `gets(str1);` | Gets a line of data from the keyboard and stores it as a string in str1 (without '\n'). |
| `c1 = getchar();` | Gets a character from the keyboard and stores its int character code in c1, or stores EOF in c1 on end of file. |
| `putchar(c1);` | Displays character value of c1. |
| `sprintf(s, "%d + %d = %d", x, y, x + y);` | If x is 3 and y is 4, builds and returns the string "3 + 4 = 7". |
| `sscanf("14.3 -5", "%lf%d", &p, &n);` | Stores 14.3 in p and -5 in n. |

# Calls to Character Functions

| Statement | Effect |
|---|---|
| `if (islower(c1)) c1 = toupper(c1);` | If c1's value is 'q', stores 'Q' in c1. |
| `isdigit(c2)` | Returns 1 (true) if c2 is one of the characters '0', '1', '2', '3', '4', '5', '6', '7', '8', '9'. |

# Calls to String Library

| Statement | Effect |
|---|---|
| `strlen(a_string)` | Returns the number of characters in the string a_string up to but not including the null character. |
| `strcmp(str1, str2)` | Returns a negative integer if str1 precedes str2 alphabetically, a positive integer if str2 precedes str1, and zero if str1 and str2 are equal. |
| `strncmp(str1, str2, 4)` | Compares first four characters of str1 to first four characters of str2, returning a negative integer if the str1 substring precedes the str2 substring alphabetically, a positive integer if it follows, and zero if the substrings are equal. |
| `strcpy(str_result, str_src)` | Copies all characters of str_src including the null character into str_result. Assumption is that str_result has enough room for all these characters. |
| `strncpy(str_result, str_src, 10)` | Copies first ten characters of str_src into str_result. Assumption is that str_result has room for all ten. Characters stored include '\0' only if strlen(str_src) < 10. |