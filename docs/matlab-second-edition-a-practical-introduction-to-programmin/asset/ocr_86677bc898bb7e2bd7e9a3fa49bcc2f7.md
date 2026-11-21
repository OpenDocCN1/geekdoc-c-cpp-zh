function reads text data from a file and stores the data in a cell array; it also uses conversion formats. The fgetl and fgets functions both read strings from a file one line at a time; the difference is that the fgets keeps the newline character if there is one at the end of the line, whereas the fgetl function gets rid of it. All of these functions require first opening the file, and then closing it when finished.

Since the fgetl and fgets functions read one line at a time, these functions are typically inside some form of a loop. The fscanf and textscan functions can read the entire data file into one data structure. In terms of level, these two functions are somewhat in between the load function and the lower-level functions such as fgetl. The file must be opened using fopen first, and should be closed using fclose after the data have been read. However, no loop is required; they will read in the entire file automatically into a data structure.

We will concentrate first on the fgetl function, which reads strings from a file one line at a time. The fgetl function affords more control over how the data are read than other input functions. The fgetl function reads one line of data from a file into a string; strings functions can then be used to manipulate the data. Since fgetl only reads one line, it is normally placed in a loop that keeps going until the end of the file is reached. The function feof returns logical true if the end of the file has been reached. The function call feof(fid) would return logical true if the end of the file has been reached for the file identified by fid, or logical false if not.

A general algorithm for reading from a file into strings would be:

+   - Attempt to open the file.
+     - Check to ensure that the file open was successful.
+   - If opened, loop until the end of the file is reached.
+     - For each line in the file,
+       - read it into a string
+       - manipulate the data
+   - Attempt to close the file.
+     - Check to make sure that the file close was successful.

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