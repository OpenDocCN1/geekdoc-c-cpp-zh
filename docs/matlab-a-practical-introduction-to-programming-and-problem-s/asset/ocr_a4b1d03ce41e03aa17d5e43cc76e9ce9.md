# ## SUMMARY

# ### Common Pitfalls

+   - Misspelling a file name, which causes a file open to be unsuccessful
+   - Using a lower-level file I/O function, when `load` or `save` could be used
+   - Forgetting that `fscanf` reads columnwise into a matrix, so every line in the file is read into a column in the resulting matrix
+   - Forgetting that `fscanf` converts characters to their ASCII equivalents
+   - Forgetting that `textscan` reads into a cell array (so curly braces are necessary to index)
+   - Forgetting to use the permission string 'a' for appending to a file (which means the data already in the file would be lost if 'w' was used!)

# ### Programming Style Guidelines

+   - Use `load` when the file contains the same kind of data on every line and in the same format on every line.
+   - Always close files that were opened.
+   - Always check to make sure that files were opened and closed successfully.
+   - Make sure that all data are read from a file; for example, use a conditional loop to loop until the end of the file is reached rather than using a `for` loop.
+   - Be careful to use the correct formatting string when using `fscanf` or `textscan`.
+   - Store groups of related variables in separate MAT-files.

| MATLAB Functions and Commands | | |
|---|---|---|
| fopen | fgetl | xlswrite |
| fclose | fgets | xlsread |
| fscanf | feof | |
| textscan | fprintf | |

# ## Exercises

1. Write a script that will read from a file x and y data points in the following format:

```
x 0 y 1
x 1.3 y 2.2
x 2.2 y 6
x 3.4 y 7.4
```

The format of every line in the file is the letter 'x', a space, the x value, space, the letter 'y', space, and the y value. First, create the data file with 10 lines in this format. Do this by using the Editor/Debugger, and then File Save As xyp1ts.dat. The script will attempt to open the data file and error-check to make sure that it was opened. If so, it uses a for loop and fgetl to read each line as a string. In the loop, it