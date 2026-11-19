string * were a type, then what would be the type for an array of strings? That would be string *. Since string is actually char *, the type of string * is char **.

The argument argv is an array of strings. The first element of this array argv[0] is a string and its type is char *. The first letter of the first string is argv[0][0]. The type of argv[0][0] is char. Please review Section 4.8 for the type rules. When calling the main function, the arguments are provided by the operating system, more precisely, by the shell program in the Terminal. Since main is also a function, the arguments are stored on the call stack. This is how to execute a program called prog with "some arguments":

```
$ ./prog some arguments
```

When running this program, "some" and "arguments" are called the command-line arguments. There are three arguments so argc is 3, including ./prog itself. The value of argv is the address of the first element, i.e., &argv[0]. Table 6.1 shows the call stack. Assume char is one byte, int is four bytes, and a pointer is eight bytes. We can use argv[0] to get the first string. The value of argv is the address of argv[0]. As with all arrays, the addresses of argv[0], argv[1], and argv[2] are contiguous. Since argv[0], argv[1], and argv[2] are strings, each of them is also a pointer storing the starting address of the first letter in each of those strings. The value of argv[0] is the address of argv[0][0]. To make it clear a horizontal line separates the strings. Everything still belongs to the same frame.

| Frame | Symbol | Address | Value |
| :--- | :--- | :--- | :--- |
| main | argv[2] [9] | 157 | \0 |
| | argv[2] [8] | 156 | t |
| | argv[2] [7] | 155 | s |
| | argv[2] [6] | 154 | n |
| | argv[2] [5] | 153 | e |
| | argv[2] [4] | 152 | m |
| | argv[2] [3] | 151 | u |
| | argv[2] [2] | 150 | g |
| | argv[2] [1] | 149 | r |
| | argv[2] [0] | 148 | a |
| | argv[1] [4] | 147 | \0 |
| | argv[1] [3] | 146 | e |
| | argv[1] [2] | 145 | m |
| | argv[1] [1] | 144 | o |
| | argv[1] [0] | 143 | s |
| | argv[0] [6] | 142 | \0 |
| | argv[0] [5] | 141 | g |
| | argv[0] [4] | 140 | o |
| | argv[0] [3] | 139 | r |
| | argv[0] [2] | 138 | p |
| | argv[0] [1] | 137 | / |
| | argv[0] [0] | 136 | . |
| | argv[2] | 128 | A148 |
| | argv[1] | 120 | A143 |
| | argv[0] | 112 | A136 |
| | argv | 104 | A112 |
| | argc | 100 | 3 |

# 6.4 Count Substrings

How can we count the occurrences of a substring? For example, "ice" is a substring of "nice" and it occurs only once. In the string, "This is his history book", the substring "is" occurs 4 times: "Th**is** **is** h**is**tory book". The following program combines what we have learned about strstr and argv to count the occurrences of a substring.

```
// CH06:countsubstr.c
// count the occurrence of a substring
// argv[1] is the longer string
// argv[2] is the shorter string
// argv[1] may contain space if it is enclosed by " "
```