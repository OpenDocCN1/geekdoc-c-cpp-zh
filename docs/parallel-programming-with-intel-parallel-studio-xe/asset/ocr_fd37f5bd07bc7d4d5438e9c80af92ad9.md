![](bbox=[0.146, 0.116, 0.393, 0.303])

# FIGURE 13-5: A typical Sudoku puzzle that stores its numbers into 128-bit variables

To find out if a puzzle holds a particular value, predefined masks are used. The masks are again held in an array of 128-bit SSE variables:

```
_m128i BinBox[9]; // holds binary mask of all boxes
_m128i BinRow[9]; // holds binary mask of all rows
_m128i BinColumn[9]; // holds binary mask of all columns
```

These masks hold binary bitmaps representing a whole row, column, or box, as shown in Figure 13-6: BinRow[0] represents the first row; BinRow[1] represents the second row; and so on. For example:

```
BinRow[1] = 0x3FE00; // mask for row 2
BinBox[0] = 0x1CE07; // mask for box 1
```

To check if row 2 contains a 3 now only requires the mask of row 2 to be ANDed with the variable for number 3, as follows:

```
Result = BinRow[1] & BinNum[2];
```

The result will be nonzero if row 1 does contain a 3; otherwise, the result will be zero.

The first version of the Sudoku generator did not use SSE instructions or intrinsics. Reworking the first version of the code to use SSE2 registers took a significant amount of time. Using SSE2 registers and adding SSE intrinsics resulted in a speedup of several hundred times using the same hardware.

![](bbox=[0.53, 0.66, 0.8, 0.88])

Using SSE intrinsics does have drawbacks, because it is possible to end up locking your implementation to a particular generation of architecture. Also, the long names of the SSE functions can make your C++ code almost unreadable, and there is a significant learning curve for the programmer to climb. Only experience can determine when it is advantageous to use intrinsics. However, in the case of the Sudoku generator, the performance improvement far outweighed the extra effort required.

# FIGURE 13-6: The rows, columns, and boxes of the Sudoku grid are represented by an array of registers