| Address | Little Endian Value | Big Endian Value |
|---|---|---|
| A+24 | 0X12 | 0X78 |
| A+16 | 0X34 | 0X56 |
| A+8 | 0X56 | 0X34 |
| A | 0X78 | 0X12 |

| Address | A | A+8 | A+16 | A+24 |
|---|---|---|---|---|
| Little Endian | 0X78 | 0X56 | 0X34 | 0X12 |
| Big Endian | 0X12 | 0X34 | 0X56 | 0X78 |

FIGURE 27.7: Big indian and little indian are different formats to store data 0X12345678.

0000 0000 0000 0000 0000 0000 0000 1010. When this number is stored inside a computer file, the rightmost byte (0001 1010) is stored first and the leftmost byte (0000 0000) is stored last. This is called _little endian_ and is used in Intel processors. This program is tested on an Intel processor; thus, the program’s output uses little endian. In contrast, _big endian_ stores the leftmost byte first and the rightmost byte last. Big endian is used by some other processors, such as the Motorola 68 family. Consider number 0X12345678 (hexadecimal). If it is stored in the little endian format, the four bytes are ordered as 0X78 0X56 0X34 0X12 in the increasing addresses. If it is stored in the big endian format, the four bytes are ordered as 0X12 0X34 0X56 0X78. These two data formats can be explained in Figure 27.7. Figure 27.7 (a) shows the addresses vertically in the descending order from bottom to top. In little endian, 0X12 (the leftmost byte) appears on the top and 0X78 (the rightmost byte) appears at the bottom. Figure 27.7 (b) rearranges the addresses horizontally and the rightmost byte 0X78 appears first in endian. As a reminder, page 337 mentioned that `ntohs` can be used to handle the differences between big and little endian.

For the compressed file, after the post-order description of the tree, the next four bytes are the original file’s length without padding. After the length is a new line character `\n`. The next five bytes are

```
0001 1010 0000 0000 0000 0000 0000 0000 0000 1010
```

Space is added for better readability. The first byte 0001 1010 is 26, the length of the original file. The next three bytes are zeros. The fifth byte is the new line character 0000 1010. After the length and the new line, there are 11 zeros (for 11 #), followed by 15 ones (for 15 /). Only 26 bits are used and 6 zeros are padded at the end (to make the codes a multiple of 8). These are the codes for the data:

```
0000 0000 0001 1111 1111 1111 1100 0000
```

Now, we can put all bytes together:

```
1001 0001 1100 1011 1100 0000 0000 1010
0001 1010 0000 0000 0000 0000 0000 0000 0000 1010
0000 0000 0001 1111 1111 1111 1100 0000
```

This binary file cannot be read or modified by typical text editors. Instead, we need tools that can convert the bits into characters (i.e., ‘0’ or ‘1’) for humans. In Linux `xxd` is a tool showing the bits in a binary file. This is the output of `xxd -b` when reading the compressed file.

```
00000000: 10010001 11001011 11000000 00001010 00011010 00000000 00000000 ......
00000006: 00000000 00000000 00001010 00000000 00011111 11111111 ......
0000000c: 11000000
```