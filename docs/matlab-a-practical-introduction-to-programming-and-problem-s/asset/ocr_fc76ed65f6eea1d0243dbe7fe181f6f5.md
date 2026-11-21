dimension. For example, the following would read in the same file just specified; each line contains a number, followed by a space and then a character.

```
>> fid = fopen('subjexp.dat');
```

```
>> mat = fscanf(fid, '%f %c', [2 inf])
mat =
    5.3000   2.2000   3.3000   4.4000   1.1000
   97.0000  98.0000  97.0000  97.0000  98.0000
```

```
>> fclose(fid);
```

The fopen opens the file for reading. The fscanf then reads from each line one double and one character, and places each pair in separate columns in the matrix (in other words, every line in the file becomes a column in the matrix). Note that the space in the format string is important: '%f %c' specifies that there is a float, a space, and a character. The dimensions specify that the matrix to have two rows, by however many columns are necessary (equal to the number of lines in the file). Since matrices store values that are all the same type, the characters are stored as their ASCII equivalents in the character encoding (e.g., 'a' is 97).

Once this matrix has been created, it may be more useful to separate the rows into vector variables and to convert the second back to characters, which can be accomplished as follows:

```
>> nums = mat(1, :);
```

```
>> charcodes = char(mat(2, :))
charcodes =
abbaab
```

Of course, the results from fopen and fclose should be checked but were omitted here for simplicity.

# PRACTICE 9.2

Write a script to read in this file using fscanf, and sum the numbers.

# QUICK QUESTION!

Instead of using the dimensions [2 inf] in the fscanf function, could we use [inf 2]? Answer: No. [inf 2] would not work. Because fscanf reads each row from the file into a column in the matrix, the number of rows in the resulting matrix is known but the number of columns is not.