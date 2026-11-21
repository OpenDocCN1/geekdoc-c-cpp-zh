```
>> subjdata(2)
ans =
 a
 b
 a
 b
```

To refer to individual values from the vector, it is necessary to index into the cell array using curly braces and then index into the vector using parentheses. For example, to refer to the third number in the first element of the cell array:

```
>> subjdata{1}(3)
ans =
 3.3000
```

A script that reads in these data and echo prints is shown here:

```
textscanex.m
% Reads data from a file using textscan
fid = fopen('subjexp.dat');
if fid == -1
    disp('File open not successful')
else
    % Reads numbers and characters into separate elements
    % in a cell array
    subjdata = textscan(fid, '%f %c');
    len = length(subjdata{1});
    for i=1:len
        fprintf('%i %f %c\n',subjdata{1}(i),subjdata{2}(i))
    end

    closeresult = fclose(fid);
    if closeresult == 0
        disp('File close successful')
    else
        disp('File close not successful')
    end
end
```

Executing this script produces the following results:

```
>> textscanex
5.3 a
2.2 b
3.3 a
4.4 a
1.1 b
File close successful
```