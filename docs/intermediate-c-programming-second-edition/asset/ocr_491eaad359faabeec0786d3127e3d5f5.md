C provides many more functions for processing strings. You can find a list of the C's string processing functions by typing into the Terminal:

```
$ man string
```

man stands for “manual”. The manual displays a list of functions related to processing strings, for example strcat.

# 6.5 Problems

# 6.5.1 Compare Strings

The manual of strcmp says that it returns a negative value if the first string is less than the second. Does that mean strcmp returns -1 when the first string is less than the second?

# 6.5.2 Count Substring-1

Consider the program on page 74. What is the output when the inputs: argv[1] is “ECECECECE” and argv[2] is “ECE”?

# 6.5.3 Count Substring-2

What change is needed so that each match of argv[2] consumes as many characters as argv[2] and a character in argv[1] cannot be counted multiple times? Using the previous example consider argv[1] is “ECECECECE” and argv[2] is “ECE”. The first three letters are used for the first match. Thus, the second match should be found in “CECECE”.