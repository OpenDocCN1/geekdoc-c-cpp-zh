
30. Modify the script in Exercise 29 to be more general: the string could store the coordinates in any order, for example, it could store 'y 6.4 x 3.1'.

31. Write a script that will be a temperature converter. The script prompts the user for a temperature in degrees Fahrenheit, and then uses the menu function to let the user choose whether to convert temperature to degrees Celsius or degrees Kelvin. The user's temperature should be in the title of the menu. The script will then print the converted temperature. The conversions are C = (F – 32) * 5/9 and K = C + 273.15.

32. Write a function called readthem that prompts the user for a string consisting of a number immediately followed by a letter of the alphabet. The function error-checks to make sure that the first part of the string is actually a number, and to make sure that the last character is actually a letter of the alphabet. The function returns the number and letter as separate output arguments. Note: If a string 'S' is not a number, str2num(S) returns the empty vector. An example of calling the function follows:

```
>> [num let] = readthem
Please enter a number immediately followed
by a letter of the alphabet
Enter a # and a letter: 3.34
Error: Enter a # and a letter: xyz4.5t
Error: Enter a # and a letter: 3.21f

num =
 3.2100

let =
f
```

33. Assume that you have the following function and that it has not yet been called.

```
strfunc.m
function strfunc(instr)
persistent mystr
if isempty(mystr)
    mystr = ' ';
end
mystr = strcat(instr,mystr);
fprintf('The string is \%s\n',mystr)
end
```

What would be the result of the following sequential expressions?

```
strfunc('hi')
strfunc('hello')
```

34. Explain in words what the following function accomplishes (not step by step, but what the end result is).

```
function out = dostr(inp)
persistent str
[w r] = strtok(inp);
str = strcat(str,w);
out = str;
end
```

35. Write the beautymath script described in Chapter 4, Exercise 19, as a string problem.

## Data Structures: Cell Arrays and Structures

**KEY WORDS**
- data structures
- cell array
- structures
- fields
- database
- record
- content indexing
- cell indexing
- comma-separated list
- vector of structures
- nested structure

**CONTENTS**
- 8.1. Cell Arrays.......246
- 8.2. Structures...252

Data structures are variables that store more than one value. For it to make sense to store more than one value in a variable, the values should somehow be logically related. There are many different kinds of data structures. We have already working with one kind, arrays (e.g., vectors and matrices). An array is a data structure in which all of the values are logically related in that they are of the same type, and represent in some sense “the same thing.” So far, that has been true for the vectors and matrices that we have used. We use vectors and matrices when we want to be able to loop through them (or essentially have this done for us using vectorized code).

A cell array is a kind of data structure that stores values of different types. Cell arrays can be vectors or matrices; the different values are referred to as the elements of the array. One very common use of a cell array is to store strings of different lengths. Cell arrays actually store pointers to the stored data.

Structures are data structures that group together values that are logically related, but are not the same thing and not necessarily the same type. The different values are stored in separate fields of the structure.

One use of structures is to set up a *database* of information. For example, a professor might want to store for every student in a class the student's name, university ID number, grades on all assignments and quizzes, and so forth. In many programming languages and database programs, the terminology is that within a database file, there would be one *record* of information for each student; each separate piece of information (name, quiz 1 score, and so on) would be called a *field* of the record. In the MATLAB® software these records are called structures.

Both cell arrays and structures can be used to store values that are different types in a single variable. The main difference between them is that cell arrays are indexed, and can therefore be used with loops or vectorized code. Structures, on the other hand, are not indexed; the values are referenced using the names of the fields, which can be more mnemonic than indexing.

### 8.1 CELL ARRAYS

One type of data structure that MATLAB has but is not found in many programming languages is a *cell array*. A cell array in MATLAB is an array, but unlike the vectors and matrices we have used so far, elements in cell arrays are cells that can store different types of values.

#### 8.1.1 Creating cell arrays

There are several ways to create cell arrays. For example, we will create a cell array in which one element will store an integer, one element will store a character array, one element will store a vector, and one element will store a string. Just like with the arrays we have seen so far, this could be a 1 x 4 row vector, a 4 x 1 column vector, or a 2 x 2 matrix. The syntax for creating vectors and matrices is the same as before. Values within rows are separated by spaces or commas, and rows are separated by semicolons. However, for cell arrays, curly braces are used rather than square brackets. For example, the following creates a row vector cell array with the four types of values:

```
>> cellrowvec = {23, 'a', 1:2:9, 'hello'}
cellrowvec =
[ 23] 'a' [ 1 x 5 double] 'hello'
```

To create a column vector cell array, the values are instead separated by semicolons:

```
>> cellcolvec = {23; 'a'; 1:2:9; 'hello'}
cellcolvec =
[23]
'a'
[1 x 5 double]
'hello'
```

This method creates a 2 x 2 cell array matrix:

```
>> cellmat = {23 'a'; 1:2:9 'hello'}
cellmat =
  [ 23]    'a'
  [1x5 double]    'hello'
```

Another method of creating a cell array is to simply assign values to specific array elements and build it up element by element. However, as explained before, extending an array element by element is a very inefficient and time-consuming method.

It is much more efficient, if the size is known ahead of time, to preallocate the array. For cell arrays, this is done with the cell function. For example, to preallocate a variable mycellmat to be a 2 x 2 cell array, the cell function would be called as follows:

```
>> mycellmat = cell(2,2)
mycellmat =
  [ ]    [ ]
  [ ]    [ ]
```

Note that this is a function call, so the arguments to the function are in parentheses; a matrix is created in which all of the elements are empty vectors. Then, each element can be replaced by the desired value. How to refer to each element to accomplish this will be explained next.

#### 8.1.2 Referring to and displaying cell array elements and attributes

Just like with the other vectors we have seen so far, we can refer to individual elements of cell arrays. However, with cell arrays, there are two different ways to do this. The elements in cell arrays are cells. These cells can contain different types of values. With cell arrays, you can refer to the cells, or to the contents of the cells.

Using curly braces for the subscripts will reference the contents of a cell; this is called content indexing. For example, this refers to the contents of the second element of the array cellrowvec; ans will have the type char:

```
>> cellrowvec{2}
ans =
a
```

Row and column subscripts are used to refer to the contents of an element in a matrix (again using curly braces):

```
>> cellmat{1,1}
ans =
23
```

Values can be assigned to cell array elements. For example, after preallocating the variable mycellmat in the previous section, the elements can be initialized:

```
>> mycellmat{1,1} = 23
mycellmat =
[23]  []
[]    []
```

Using parentheses for the subscripts references the cells; this is called cell indexing. For example, this refers to the second cell in the cell array cellcolvec; ans will be a 1 x 1 cell array:

```
>> cellcolvec(2)
ans =
'a'
```

When an element of a cell array is itself a data structure, only the type of the element is displayed when the cells are shown. For example, in the previous cell arrays, the vector is shown just as "1 x 5 double" (this is a high-level view of the cell array). This is what will be displayed with cell indexing; content indexing would display its contents:

```
>> cellmat(2,1)
ans =
[1x5 double]
```

```
>> cellmat{2,1}
ans =
 1   3   5   7   9
```

Since this element is a vector, parentheses are used to refer to its elements. For example, the fourth element of the previous vector is:

```
>> cellmat{2,1}(4)
ans =
 7
```

Note that the index into the cell array is given in curly braces, and then parentheses are used to refer to an element of the vector.

One can also refer to subsets of cell arrays, such as in the following:

```
>> cellcolvec{2:3}
ans =
'a'

ans =
 1   3   5   7   9
```

Note, however, that MATLAB stored cellcolvec{2} in the default variable ans, and then replaced that with the value of cellcolvec{3}. Using content indexing returns
