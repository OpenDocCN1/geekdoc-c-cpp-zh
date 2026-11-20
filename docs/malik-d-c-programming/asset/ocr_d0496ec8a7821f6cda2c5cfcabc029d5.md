NOTE
When you input a C-string using an input device, such as the keyboard, you do not include the double quotes around it unless the double quotes are part of the string. For example, the C-string "Hello" is entered as Hello.

Recall that the extraction operator, >>, skips all leading whitespace characters and stops reading data into the current variable as soon as it finds the first whitespace character or invalid data. As a result, C-strings that contain blanks cannot be read using the extraction operator, >>. For example, if first name and last name are separated by blanks, they cannot be read into name.

How do you input C-strings with blanks into a character array? Once again, the function get comes to our rescue. Recall that the function get is used to read character data. Until now, the form of the function get that you have used (Chapter 3) read only a single character. However, the function get can also be used to read strings. To read C-strings, you use the form of the function get that has two parameters. The first parameter is a C-string variable; the second parameter specifies how many characters to read into the string variable.

To read C-strings, the general form (syntax) of the get function, together with an input stream variable such as cin, is:

```
cin.get(str, m + 1);
```

This statement stores the next m characters, or all characters until the newline character '\n' is found, into str. The newline character is not stored in str. If the input C-string has fewer than m characters, then the reading stops at the newline character.

Consider the following statements:

```
char str[31];
cin.get(str, 31);
```

If the input is:

William T. Johnson

then "William T. Johnson" is stored in str. Suppose that the input is:

Hello there. My name is Mickey Blair.

which is a string of length 37. Because str can store, at most, 30 characters, the C-string "Hello there. My name is Mickey" is stored in str.

Now, suppose that we have the statements:

```
char str1[26];
char str2[26];
char discard;
```

and the two lines of input:

Summer is warm.
Winter will be cold.

Further, suppose that we want to store the first C-string in str1 and the second C-string in str2. Both str1 and str2 can store C-strings that are up to 25 characters in length. Because