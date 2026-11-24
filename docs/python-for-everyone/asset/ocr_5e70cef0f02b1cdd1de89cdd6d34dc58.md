| Method | Returns |
| :--- | :--- |
| s.split()<br>s.split(sep)<br>s.split(sep, maxsplit) | Returns a list of words from string s. If the string sep is provided, it is used as the delimiter; otherwise, any white space character is used. If maxsplit is provided, then only that number of splits will be made, resulting in at most maxsplit + 1 words. |
| s.rsplit(sep, maxsplit) | Same as asplit except the splits are made starting from the end of the string instead of from the front. |
| s.splitlines() | Returns a list containing the individual lines of a string split using the newline character \\n as the delimiter. |

| Statement | Result | Comment |
| :--- | :--- | :--- |
| string = "a,bc,d"<br>string.split(",") | "a" "bc" "d" | The string is split at each comma. |
| string = "a b c"<br>string.split() | "a" "b" "c" | The string is split using the blank space as the delimiter. Consecutive blank spaces are treated as one space. |
| string = "a b c"<br>string.split(" ") | "a" "b" "" "c" | The string is split using the blank space as the delimiter. With an explicit argument, the consecutive blank spaces are treated as separate delimiters. |
| string = "a:bc:d"<br>string.split(":", 2) | "a" "bc:d" | The string is split into 2 parts starting from the front. The split is made at the first colon. |
| string = "a:bc:d"<br>string.rsplit(":", 2) | "a:bc" "d" | The string is split into 2 parts starting from the end. The split is made at the last colon. |

# 7.2.3 Reading Characters

Read one or more characters with the read method.

Instead of reading an entire line, you can read individual characters with the read method. The read method takes a single argument that specifies the number of characters to read. The method returns a string containing the characters. When supplied with an argument of 1,

```
char = inputfile.read(1)
```

the read method returns a string consisting of the next character in the file. Or, if the end of the file is reached, it returns an empty string "". The following loop processes the contents of a file, one character at a time:

```
char = inputfile.read(1)
```