+   comment starts with hash character (i.e., “#”) and continues until end of line

+   file consists of sequence of commands

+   command consists of following (in order):

+   command name

+   opening parenthesis

+   whitespace-separated arguments

+   closing parenthesis

+   command example:

```
cmake_minimum_required(VERSION 3.1)
```

+   command names are case insensitive

+   anything in double quotes treated as single argument; for example, as in:

```
message("Hello World")
```

+   backslash character can be used to escape character such as double quote; for example, as in:

```
message("\${X} is not a variable expansion")
```