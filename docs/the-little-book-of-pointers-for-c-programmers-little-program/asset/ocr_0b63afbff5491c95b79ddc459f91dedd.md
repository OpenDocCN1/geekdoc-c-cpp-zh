# What is Data Alignment?

To understand data alignment, imagine that I am storing my struct in a matrix of cells, like in a spreadsheet.

| A | A | A | A |   |   |   |   |
|---|---|---|---|---|---|---|---|
| B | B | B | B | B | B | B | B |
| C | C | C | C |   |   |   |   |
| D | D | D | D | D | D | D | D |

+   - The int A takes 4 bytes.
+   - The double B takes 8 bytes.
+   - The int c takes 4 bytes.
+   - The long long int D takes 8 bytes.

These data fields are arranged in memory much as I’ve arranged them in the cells of my spreadsheet. They form a nice, neat, regular matrix. It’s not exactly the way memory is arranged in your computer but it might be useful to imagine it that way.

The fields of the struct are aligned so that they all start at predefined boundaries. An 8 byte data type such as B (double) or D (long long int) is aligned so it starts at an 8-byte boundary.

To visualise that in a spreadsheet, if I start counting along the cells in my matrix of cells, each 8-byte data type needs to start at some multiple of 8-bytes of memory from the start of the matrix. I count the cells – the bytes – used by A: 1,2,3,4. Then I get to cell 5 in the first row. But my double, B, can’t start here, where the 4-byte int ends because that’s a 4-byte boundary.

So I carry on counting along the 4 empty cells in the first row (or unused bytes in memory): 5,6,7,8. These empty cells to the right of A aren’t used but they *are* important. They are there to *pad out the gap* between the 4-byte int (A) and the 8-byte double (B) to ensure that the double starts at an 8-byte boundary.

In my code I have used the calloc() function to allocate memory:

```
```c
p = (MYSTRUCT*)calloc(COUNT, sizeof(MYSTRUCT));
```
```

As I explained in Chapter 4, calloc() initializes memory with zeros. So the memory locations that aren’t initialized with data from the fields of my struct will contain zeros. It isn’t an absolute requirement to initialize memory in this way but it’s a