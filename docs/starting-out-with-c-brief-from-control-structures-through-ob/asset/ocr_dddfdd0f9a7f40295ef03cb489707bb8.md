# Figure 12-8

![](bbox=[0.26, 0.135, 0.735, 0.285])

you remember that “p” stands for “put” and “g” stands for “get.” seekp is used with files that you put data into, and seekg is used with files you get data out of.)

Here is an example of seekp’s usage:

```
file.seekp(20L, ios::beg);
```

The first argument is a long integer representing an offset into the file. This is the number of the byte you wish to move to. In this example, 20L is used. (Remember, the L suffix forces the compiler to treat the number as a long integer.) This statement moves the file’s write position to byte number 20. (All numbering starts at 0, so byte number 20 is actually the twenty-first byte.)

The second argument is called the mode, and it designates where to calculate the offset from. The flag ios::beg means the offset is calculated from the beginning of the file. Alternatively, the offset can be calculated from the end of the file or the current position in the file. Table 12-7 lists the flags for all three of the random-access modes.

# Table 12-7

| Mode Flag | Description |
|---|---|
| ios::beg | The offset is calculated from the beginning of the file. |
| ios::end | The offset is calculated from the end of the file. |
| ios::cur | The offset is calculated from the current position. |

Table 12-8 shows examples of seekp and seekg using the various mode flags.

Notice that some of the examples in Table 12-8 use a negative offset. Negative offsets result in the read or write position being moved backward in the file, while positive offsets result in a forward movement.

Assume the file letters.txt contains the following data:

```
abcdefghijklmnopqrstuvwxyz
```

Program 12-17 uses the seekg function to jump around to different locations in the file, retrieving a character after each stop.