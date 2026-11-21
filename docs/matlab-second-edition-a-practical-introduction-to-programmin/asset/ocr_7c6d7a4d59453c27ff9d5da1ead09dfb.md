on each line. Thus, when looking for the next number it would skip over the newline character.)

Since we know that every line in the file contains both ‘X’ and ‘Y’, not just any random characters, we can build that into the format string:

```
% using fscanf method 2
mat = fscanf(fid, '*x%f\y\n', [2 inf]);
x = mat(1, :);
y = mat(2, :);
```

In this case the characters ‘X’ and ‘Y’ are not read into the matrix, so the matrix only has the x coordinates (in the first row) and the y coordinates (in the second row).

Finally, to use the textscan function, we could put ‘%c’ in the format string for the ‘X’ and ‘Y’ characters, or build those in as with fscanf. If we build those in, the format string essentially specifies that there are four columns in the file, but it will only read the columns with the numbers into the cell vectors in the cell array xydat. The reason that the newline character is not necessary is that with textscan, the format string specifies what the columns look like in the file, whereas with fscanf, it specifies the format of every line in the file. Thus, it is a slightly different way of viewing the file format.

```
% using textscan
xydat = textscan(fid, '*x%f*y');
x = xydat{1};
y = xydat{2};
```

To summarize, we have now seen four methods of reading from a file. The function load will work only if the values in the file are all the same type and the same number of values are on every line in the file, so that they can be read into a matrix. If this is not the case, lower-level functions must be used. To use these, the file must be opened first and then closed when the reading has been completed.

The fscanf function will read into a matrix, converting the characters to their ASCII equivalents. The textscan function will instead read into a cell array that stores each column from the file into separate column vectors of the cell array. Finally, the fgetl function can be used in a loop to read each line from the file as a separate string and string manipulating functions must then be used to break the string into pieces and convert to numbers.