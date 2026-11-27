Table 10-3 (continued)

| Function | Description |
|---|---|
| strcpy | Accepts two C-strings or pointers to two C-strings as arguments. The function copies the second C-string to the first C-string. The second C-string is left unchanged.<br>Example Usage: `strcpy(string1, string2);` |
| strncat | Accepts two C-strings or pointers to two C-strings, and an integer argument. The third argument, an integer, indicates the maximum number of characters to copy from the second C-string to the first C-string.<br>Example Usage: `strncat(string1, string2, n);` |
| strncpy | Accepts two C-strings or pointers to two C-strings, and an integer argument. The third argument, an integer, indicates the maximum number of characters to copy from the second C-string to the first C-string. If it is less than the length of `string2`, the null terminator is not automatically appended to `string1`. If `n` is greater than the length of `string2`, `string1` is padded with `\'\0\'` characters.<br>Example Usage: `strncpy(string1, string2, n);` |
| strcmp | Accepts two C-strings or pointers to two C-strings arguments. If `string1` and `string2` are the same, this function returns 0. If `string1` is alphabetically greater than `string1`, it returns a negative number. If `string2` is alphabetically less than `string1`, it returns a positive number.<br>Example Usage: `if (strcmp(string1, string2))` |
| strstr | Accepts two C-strings or pointers to two C-strings as arguments. Searches for the first occurrence of `string2` in `string1`. If an occurrence of `string2` is found, the function returns a pointer to it. Otherwise, it returns a NULL pointer (address 0).<br>Example Usage: `cout << strstr(string1, string2);` |

# Checkpoint

10.6 Write a short description of each of the following functions:

+   - strlen
+   - strcat
+   - strcpy
+   - strncat
+   - strncpy
+   - strcmp
+   - strstr

10.7 What will the following program segment display?

```
char dog[] = "Fido";
cout << strlen(dog) << endl;
```

10.8 What will the following program segment display?

```
char string1[16] = "Have a ";
char string2[9] = "nice day";
strcat(string1, string2);
cout << string1 << endl;
cout << string2 << endl;
```