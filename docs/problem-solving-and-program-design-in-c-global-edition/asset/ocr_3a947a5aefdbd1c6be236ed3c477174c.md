| Function's Purpose | Output Parameter Type(s) | Input Parameter Type(s) | Where Defined |
|---|---|---|---|
| `strcpy` copies n characters of one string into another. | `char *` (string result) | `const char *` (source string) `int` | string |
| `strcat` concatenates one string on the end of another. | `char *` (input/output argument — first string and string result) | `const char *` (second source string) | string |
| `strlen` finds the length of its argument, counting the letters that precede the null character. | none | `const char *` (source string) | string |
| `strncat` concatenates two arguments by adding up to n characters from the second argument to the end of the first argument. | `char *` (input/output argument — first source string and string result) | `const char *` (second source string) `int` (maximum number of characters to copy from second string) | string |
| `scanf` takes one line of input as a string, stores as much as will fit in its output argument, and discards the rest. | `char *` (string result) | `int` (space available in result string) | user |
| `strcmp` compares arguments and returns a negative integer if first is less than second, zero if they are equal, and a positive integer otherwise. | none | `const char *` (two input strings) | string |

2. Results differ for a, b, e.

3. parameter: s2; pointer: s1

4. The call to `scanf` may be getting a string too long to fit in `s2`, and the extra characters could be overwriting memory allocated to `s1`.

5. `char str[6]`. The longest value ("March") has five characters, and one more is needed for the null character.

6. "\m"

7. concatenation

8. `strcpy(s1, s2[3]);`

```
gets(line);
for (i = 0; i < strlen(line); ++i)
    if (isupper(line[i]))
        putchar(line[i]);
```