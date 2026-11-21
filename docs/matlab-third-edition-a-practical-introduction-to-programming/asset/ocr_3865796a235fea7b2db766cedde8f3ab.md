# Advanced File Input and Output

| file input and output | open the file | permission strings |
| :--- | :--- | :--- |
| file types | close the file | end of file |
| lower-level file I/O functions | file identifier | |

+   9.1 Lower-Level File I/O Functions...296
+   9.2 Writing and Reading Spreadsheet Files......310
+   9.3 Using MAT-files for Variables ...311

This chapter extends the input and output (I/O) concepts that were introduced in Chapter 3. In that chapter, we saw how to read values entered by the user using the input function, and also the output functions disp and fprintf that display information in windows or on the screen. For file input and output (file I/O), we used the load and save functions that can read from a data file into a matrix, and write from a matrix to a data file. We also saw that there are three different modes or operations that can be performed on files: reading from files, writing to files (writing to the beginning of a file), and appending to files (writing to the end of a file).

There are many different file types, which use different filename extensions. Thus far, using load and save, we have worked with files in the ASCII format that typically use either the extension .dat or .txt. The load command works only if there is the same number of values in each line and the values are the same type, so that the data can be stored in a matrix, and the save command only writes from a matrix to a file. If the data to be written or file to be read is in a different format, lower-level file I/O functions must be used.

The MATLAB® software has functions that can read and write data from different file types, such as spreadsheets. For example, it can read from and write to Excel spreadsheets that have filename extensions such as .xls or .xlsx. MATLAB also has its own binary file type that uses the extension .mat. These are usually called MAT-files, and can be used to store variables that have been created in MATLAB. Beginning with MATLAB 2012b, choosing “Import Data”