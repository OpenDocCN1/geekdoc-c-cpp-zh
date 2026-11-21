
| Line | From | To |
| --- | --- | --- |
| 1 | (3, 5) | (4, 7) |
| 2 | (5, 6) | (2, 10) |
| etc. | | |

- 28. Investigate the built-in function **cell2struct** that converts a cell array into a vector of structs.
- 29. Investigate the built-in function **struct2cell** that converts a struct to a cell array.

## Advanced File Input and Output

- file input and output
- file types
- lower-level file I/O functions
- open the file
- close the file
- file identifier
- permission strings
- end of the file

- 9.1 Lower-Level File I/O Functions....278
- 9.2 Writing and Reading Spreadsheet Files.....291
- 9.3 Using MAT-Files for Variables ....293

This chapter extends the input and output concepts that were introduced in Chapter 2. In that chapter, we saw how to read values entered by the user using the input function, and also the output functions disp and fprintf that display information in windows on the screen. For file input and output (file I/O), we used the load and save functions that can read from a data file into a matrix, and write from a matrix to a data file. We also saw that there are three different operations that can be performed on files: reading from files, writing to files (implying writing to the beginning of a file), and appending to a file (writing to the end of a file).

There are many different file types, which use different filename extensions. Thus far, using load and save, we have worked with files in the ASCII format that typically use either the extension .dat or .txt. The load command works only if there are the same number of values in each line and the values are the same type, so that the data can be stored in a matrix, and the save command only writes from a matrix to a file. If the data to be written or file to be read are in a different format, lower-level file I/O functions must be used.

The MATLAB software has functions that can read and write data from different file types such as spreadsheets; typically, Excel spreadsheets have the filename extension .xls. Excel also has its own binary file type that uses the extension .mat. These are usually called MAT-files, and can be used to store variables that have been created in MATLAB.

In this chapter, we will introduce lower-level file input and output functions, as well as functions that work with different file types.

### 9.1 LOWER-LEVEL FILE I/O FUNCTIONS

When reading from a data file, the load function works as long as the data in the file are “regular”—in other words, the same kind of data on every line and in the same format on every line—so that they can be read into a matrix. However, data files are not always set up in this manner. When it is not possible to use load, MATLAB has what are called lower-level file input functions that can be used. The file must be opened first, which involves finding or creating the file and positioning an indicator at the beginning of the file. This indicator then moves through the file as it is being read from. When the reading has been completed, the file must be closed.

Similarly, the save function can write or append matrices to a file, but if the output is not a simple matrix, there are lower-level functions that write to files. Again, the file must be opened first and closed when the writing has been completed.

In general, the steps involved are:

- open the file
- read from the file, write to the file, or append to the file
- close the file

First, the steps involved in opening and closing the file will be described. Several functions that perform the middle step of reading from or writing to the file will be described subsequently.

### 9.1.1 Opening and closing a file

Files are opened with the fopen function. By default, the fopen function opens a file for reading. If another mode is desired, a “permission string” is used to specify which, for example, for writing or appending. The fopen function returns -1 if it is not successful in opening the file, or an integer value that becomes the file identifier if it is successful. This file identifier is then used to refer to the file when calling other file I/O functions. The general form is

```
fid = fopen('filename', 'permission string');
```

where fid is a variable (it can be named anything) and the permission strings include:

- r: reading (this is the default)
- w: writing
- a: appending

See help fopen for others.

After the fopen is attempted, the value returned should be tested to make sure that the file was successfully opened. For example, if attempting to open to read and the file does not exist, the fopen will not be successful. Since the fopen function returns -1 if the file was not found, this can be tested to decide whether to print an error message or to carry on and use the file. For example, if it is desired to read from a file samp.dat:

```
fid = fopen('samp.dat');
if fid == -1
    disp('File open not successful')
else
    % carry on and use the file!
end
```

Files should be closed when the program has finished reading from or writing or appending to them. The function that accomplishes this is the fclose function, which returns 0 if the file close was successful, or -1 if not. Individual files can be closed by specifying the file identifier, or if more than one file is open, all open files can be closed by passing the string 'all' to the fclose function. The general forms are:

```
closeresult = fclose(fid);
closeresult = fclose('all');
```

The fclose function should also be checked with an if-else statement to make sure that it was successful, so the outline of the code will be:

```
fid = fopen('filename', 'permission string');
if fid == -1
    disp('File open not successful')
else
    % do something with the file!

    closeresult = fclose(fid);
    if closeresult == 0
        disp('File close successful')
    else
        disp('File close not successful')
    end
end
```

### 9.1.2 Reading from files

There are several lower-level functions that read from files. The function fscanf reads formatted data into a matrix, using conversion formats such as %d for integers, %s for strings, and %f for floats (double values). The textscan function reads text data from a file and stores the data in a cell array; it also uses conversion formats. The fgetl and fgets functions both read strings from a file one line at a time; the difference is that the fgets keeps the newline character if there is one at the end of the line, whereas the fgetl function gets rid of it. All of these functions require first opening the file, and then closing when finished.

Since the fgetl and fgets functions read one line at a time, these functions are typically inside some form of a loop. The fscanf and textscan functions can read the entire data file into one data structure. In terms of level, these two functions are somewhat in between the load function and the lower-level functions such as fgetl. The file must be opened using fopen first, and should be closed using fclose after the data have been read. However, no loop is required; they will read in the entire file automatically into a data structure.

We will concentrate first on the fgetl function, which reads strings from a file one line at a time. The fgetl function affords more control over how the data are read than other input functions. The fgetl function reads one line of data from a file into a string; string functions can then be used to manipulate the data. Since fgetl only reads one line, it is normally placed in a loop that keeps going until the end of the file is reached. The function feof returns logical true if the end of the file has been reached. The function call feof(fid) would return logical true if the end of the file has been reached for the file identified by fid, or logical false if not.

A general algorithm for reading from a file into strings would be:

- Attempt to open the file.
  - Check to ensure that the file open was successful.
- If opened, loop until the end of the file is reached.
  - For each line in the file,
    - read it into a string
    - manipulate the data
- Attempt to close the file.
  - Check to make sure that the file close was successful.

The following is the generic code to accomplish these tasks:

```
fid = fopen('filename');
if fid == -1
    disp('File open not successful')
else
    while feof(fid) == 0
        % Read one line into a string variable
        aline = fgetl(fid);
        % Use string functions to extract numbers, strings,
        % etc. from the line
        % Do something with the data!
    end
    closeresult = fclose(fid);
```
