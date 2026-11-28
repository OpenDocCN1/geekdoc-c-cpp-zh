```
>> a=importdata('data1.txt')
a =
   14
   11
    8
    5
>>
```

The `importdata` function is most commonly used to read data from a text file (although it can also read other types of files) into an array. Whitespace characters (space, tab, newline) are assumed to be delimiters. The function automatically determines the dimensions and extents of the array based upon the file contents. The `textscan` function works similarly but provides more control over how the data is to be interpreted. For example:

```
>> fid1=fopen('data1.txt','r');
>> b=textscan(fid1 ,'%ld');
>> b{:}
ans =
   1
   4
   1
   1
   8
   8
   5
>> fclose(fid1);
>>
```

Using the `textscan` function, each line of the data file can be parsed using the formatting notation for the `fprintf` function. In this example, a series of one character integers were read, leading to a 6 x 1 cell array of data. The `xlsread` and `xlswrite` functions provide for the reading and writing of data to and from Microsoft Excel files. Their syntax can specify a specific worksheet within a file as well as the range of data on a worksheet. All of these file reading and writing functions provide convenient shortcuts for working with data files and support the nature of the work expected to be done with MATLAB.

# 9.4.2 Variables

All variables in MATLAB are arrays. The number of dimensions in the array, and the number of elements (size) of each dimension, are defined by the context of the operation creating the variable. For example: