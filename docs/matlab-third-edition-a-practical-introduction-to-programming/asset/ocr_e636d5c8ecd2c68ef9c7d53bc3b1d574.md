To delete an element from a vector cell array, use cell indexing:

```
>> cellrowvec
mycell =
[23]    'a'    [1x5 double]    'hello'

>> cellrowvec(2) = []
cellrowvec =
[23]    [1x5 double]    'hello'
```

For a matrix, an entire row or column can be deleted using cell indexing:

```
>> cellmat
mycell =
[1x3 double]    'a'
[1x5 double]    'hello'

>> cellmat(1,:) = []
mycell =
[1x5 double]    'hello'
```

# 8.1.3 Storing Strings in Cell Arrays

One useful application of a cell array is to store strings of different lengths. As cell arrays can store different types of values, strings of different lengths can be stored in the elements.

```
>> names = {'Sue', 'Cathy', 'Xavier'}
names =
'Sue'    'Cathy'    'Xavier'
```

This is extremely useful because, unlike vectors of strings created using char, these strings do not have extra trailing blanks. The length of each string can be displayed using a for loop to loop through the elements of the cell array:

```
>> for i = 1:length(names)
    disp(length(names{i}))
end
5
6
```

It is possible to convert from a cell array of strings to a character array and vice versa. MATLAB has several functions that facilitate this. For example, the function cellstr converts from a character array padded with blanks to a cell array in which the trailing blanks have been removed.