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
    if closeresult == 0
        disp('File close successful')
    else
        disp('File close not successful')
    end
end
```

The permission string could be included in the call to the fopen function. For example:

```
fid = fopen('filename', 'r');
```

but the ‘r’ is not necessary as reading is the default. The condition on the while loop can be interpreted as saying “while the file end-of-file is false”. Another way to write this is:

```
while ~feof(fid)
```

which can be interpreted similarly as “while we’re not at the end of the file”.

For example, assume that there is a data file “subjexp.dat”, which has on each line a number followed by a space followed by a character code. The type function can be used to display the contents of this file (as the file does not have the default extension .m, the extension on the filename must be included).

```
>> type subjexp.dat
5.3 a
2.2 b
3.3 b
4.4 a
1.1 b
```

The load function would not be able to read this into a matrix as it contains both numbers and text. Instead, the fgetl function can be used to read each