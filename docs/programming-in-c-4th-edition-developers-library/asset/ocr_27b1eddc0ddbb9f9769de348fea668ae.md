Before delving into this program, you should first learn about two nice features that C provides for dealing with character strings.

The first feature involves the initialization of character arrays. C permits a character array to be initialized by simply specifying a constant character string rather than a list of individual characters. So, for example, the statement

```
char word[] = { "Hello!" };
```

can be used to set up an array of characters called word with the initial characters 'H', 'e', 'l', 'l', 'o', '!', and '\0', respectively. You can also omit the braces when initializing character arrays in this manner. So, the statement

```
char word[] = "Hello!";
```

is perfectly valid. Either statement is equivalent to the statement

> Click here to view code image

```
char word[] = { 'H', 'e', 'l', 'l', 'o', '!', '\0' };
```

If you're explicitly specifying the size of the array, make certain you leave enough space for the terminating null character. So, in

```
char word[7] = { "Hello!" };
```

the compiler has enough room in the array to place the terminating null character. However, in

```
char word[6] = { "Hello!" };
```

the compiler can't fit a terminating null character at the end of the array, and so it doesn't put one there (and it doesn't complain about it either).

In general, wherever they appear in your program, character-string constants in the C language are automatically terminated by the null character. This fact helps functions such as printf () determine when the end of a character string has been reached. So, in the call

> Click here to view code image

```
printf ("Programming in C is fun.\n");
```

the null character is automatically placed after the newline character in the character string, thereby enabling the printf () function to determine when it has reached the end of the format string.

The other feature to be mentioned here involves the display of character strings. The special format characters %s inside a printf () format string can be used to display an array of characters that is terminated by the null character. So, if word is a null-terminated array of characters, the printf () call

```
printf ("%s\n", word);
```