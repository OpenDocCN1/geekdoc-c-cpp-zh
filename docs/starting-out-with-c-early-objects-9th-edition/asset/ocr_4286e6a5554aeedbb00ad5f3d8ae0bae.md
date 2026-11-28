on the type of encoding used to represent individual characters and is 4 bytes long when the ASCII encoding is used. The number of bytes in the binary numeric representation depends on the type of the number and is 2 bytes long when the number is a short int. The conversion of string representation to numeric is called parsing, while the reverse conversion from numeric to string is called formatting.

Although people find it natural to work with numbers in their string representation, computer hardware is better adapted to processing numbers in their binary form. This is why numbers must be parsed when input from the keyboard or from a file that has been edited by a person. It is also the reason numbers must be formatted when being output in a form that will be viewed by humans. There are times, however, when a program is outputting data to a file that will only be read by other programs and will never be viewed by humans. In those cases, formatting of numeric data during output and the parsing of numbers during input can be omitted. When data is written in unformatted form, it is said to be written in binary, and files written in this way are called binary files. In contrast, files that hold formatted data are called text files.

As a convenience to programmers, the stream insertion operator << provides automatic formatting of numbers during output. Likewise, the stream extraction operator >> provides parsing of numeric input. For example, consider the following program fragment:

```
ofstream file("num.dat");
short x = 1297;
file << x;
```

The last statement writes the contents of x to the file. When the number is written, however, it is stored as the characters '1', '2', '9', and '7'. This is illustrated in Figure 13-2.

![](bbox=[0.12, 0.53, 0.88, 0.65])

The number 1297 isn't stored in memory (in the variable x) in the fashion depicted in Figure 13-2, however. It is formatted as a binary number, occupying 2 bytes on a typical PC. Figure 13-3 shows how the number is represented in memory, using binary or hexadecimal.

![](bbox=[0.12, 0.75, 0.88, 0.9])