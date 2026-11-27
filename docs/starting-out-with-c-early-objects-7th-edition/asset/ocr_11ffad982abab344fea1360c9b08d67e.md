encoding is used. The number of bytes in the binary numeric representation depends on the type of the number and is 2 bytes long when representing an integer, 4 bytes long when representing a floating point number, and 8 bytes long when representing a double precision number. The conversion from numeric to string is called formatting.

Although people find it natural to work with computers using a decimal representation, computers handle numbers internally using binary representation. It is often debated as to why numbers must be parsed when input from a keyboard and formatted when output to a monitor edited by a person. It is also the reason why numbers must be formatted when being output to a file and parsed when being input from a file. Then, sometimes, however, when a program is outputting data to a file that will only be viewed by humans, it is often more convenient to be viewed by humans. In those cases, formatting of numeric data during output and the parsing of numeric data during input can be avoided if data is written in binary form, i.e., it is said to be written in binary, and files written in this way are called binary files. In contrast, files that hold formatted data are called text files.

As a convenience to programmers, the stream insertion operator << provides automatic formatting of numbers during output. Likewise, the stream extraction operator >> provides automatic parsing of numeric input. For example, consider the following program fragment:

```
ostr << File("num.dat");
file << x;
file << 357;
file << x;
```

The last statement writes the contents of x to the file. When the number is written, however, it is stored as the characters '1', '2', '.', and '7'. This is illustrated in Figure 13-3.

# Figure 13-3