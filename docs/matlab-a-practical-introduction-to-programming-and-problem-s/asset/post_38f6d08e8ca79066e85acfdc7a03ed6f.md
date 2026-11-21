
```
pracfn.m
function pracfn
persistent count
if isempty(count)
    count = 0;
end
count = count + 1;
fprintf('This function has been called %d times.\n',count)
```

```
printstuff.m
function printstuff
answer = 33;
fprintf('Answer is %d\n',answer)
fprintf('Answer is %d\n',answer)
```

38. Assume a matrix variable mat, as in the following example:

```
mat =
4 2 4 3 2
1 3 1 0 5
2 4 4 0 2
```

The following for loop:

```
[ r c ] = size( mat ) ;
for i = 1:r
    sumprint( mat( i,: ) )
end
```

prints this result:

```
The sum is now 15
The sum is now 25
The sum is now 37
```

Write the function sumprint.

## String Manipulation

| KEY TERMS | | |
| :--- | :--- | :--- |
| string | leading blanks | string concatenation |
| substring | trailing blanks | delimiter |
| control characters | vectors of characters | token |
| white space characters | empty string | |

- **CONTENTS**
- 7.1 Creating String Variables .....215
- 7.2 Operations on Strings .....218
- 7.3 The "Is" Functions for Strings .....234
- 7.4 Converting Between String and Number Types.....234

A **string** in the MATLAB® software consists of any number of characters and is contained in single quotes. Actually, strings are vectors in which every element is a single character, which means that many of the vector operations and functions that we have already seen work with strings.

MATLAB also has many built-in functions that are specifically written to manipulate strings. In some cases, strings contain numbers, and it is useful to convert from strings to numbers and vice versa; MATLAB has functions to do this as well.

There are many applications for using strings, even in fields that are predominantly numerical. For example, when data files consist of combinations of numbers and characters, it is often necessary to read each line from the file as a string, break the string into pieces, and convert the parts that contain numbers to number variables that can be used in computations. In this chapter the string manipulation techniques necessary for this will be introduced, and in Chapter 9 applications in file input/output will be demonstrated.

## 7.1 CREATING STRING VARIABLES

A string consists of any number of characters (including, possibly, none). The following are examples of strings:

```
''
'x'
'cat'
'Hello there'
'123'
```

A substring is a subset or part of a string. For example, 'there' is a substring within the string 'Hello there'.

Characters include letters of the alphabet, digits, punctuation marks, white space, and control characters. Control characters are characters that cannot be printed, but accomplish a task (e.g., a backspace or tab). White space characters include the space, tab, newline (which moves the cursor down to the next line), and carriage return (which moves the cursor to the beginning of the current line). Leading blanks are blank spaces at the beginning of a string, for example, ' hello' and trailing blanks are blank spaces at the end of a string.

There are several ways that string variables can be created. One is using assignment statements:

```
>>> word = 'cat';
```

Another method is to read into a string variable. Recall that to read into a string variable using the input function, the second argument 's' must be included:

```
>>> strvar = input('Enter a string: ', 's')
Enter a string: xyzabc
strvar =
xyzabc
```

If leading or trailing blanks are typed by the user, these will be stored in the string. For example, in the following the user entered four blanks and then 'xyz':

```
>>> s = input('Enter a string: ', 's')
Enter a string:  xyz
s =
xyz
```

### 7.1.1 Strings as vectors

Strings are treated as vectors of characters, or in other words, a vector in which every element is a single character, so many vector operations can be performed. For example, the number of characters in a string can be found using the length function:

Note
There is a difference between an empty string, which has a length of 0, and a string consisting of a blank space, which has a length of 1.

```
>>> length('cat')
ans =
3
```

```
>>> length(' ')
ans =
1
```

```
>> length('')
ans =
0
```

Expressions can refer to an individual element (a character within the string), or a subset of a string or a transpose of a string:

```
>> mystr = 'Hi'
>> mystr(1)
ans =
H
```

```
>> mystr'
ans =
H
i
```

```
>> sent = 'Hello there';
>> length(sent)
ans =
11
```

```
>> sent(4:8)
ans =
lo th
```

A character matrix can be created that consists of strings in every row. This is created as a column vector of strings, but the end result is that it is a matrix in which every element is a character:

```
>> wordmat = ['Hello'; 'Howdy']
wordmat =
Hello
Howdy
```

```
>> size(wordmat)
ans =
2   5
```

This created a 2 x 5 matrix of characters.

With a character matrix we can refer to an individual element, which is a character, or an individual row, that is one of the strings:

```
>> wordmat(2,4)
ans =
d
```

```
>> wordmat(1,:)
ans =
Hello
```

Note
A blank space in a string is a valid character within the string.

Since rows within a matrix must always be the same length, the shorter strings must be padded with blanks so that all strings have the same length; otherwise an error will occur.

```
>> greetmat = ['Hello '; 'Goodbye']
??? Error using ==> vertcat
CAT arguments dimensions are not consistent.

>> greetmat = ['Hello ', 'Goodbye']
greetmat =
Hello
Goodbye
>> size(greetmat)
ans =
     2     7
```

### PRACTICE 7.1

Prompt the user for a string Print the length of the string and also the last character in the string. Make sure that this works regardless of what the user enters.

## 7.2 OPERATIONS ON STRINGS

MATLAB has many built-in functions that work with strings. Some of the string manipulation functions that perform the most common operations will be described here.

### 7.2.1 Concatenation

String concatenation means to join strings together. Of course, since strings are just vectors of characters, the method of concatenating vectors works for strings, also. For example, to create one long string from two strings, it is possible to join them by putting them in square brackets:

```
>> first = 'Bird';
>> last = 'house';
>> [first last]
ans =
Birdhouse
```

The function strcat concatenates horizontally, meaning that it creates one longer string from the inputs.

```
>> first = 'Bird';
>> last = 'house';
>> strcat(first,last)
ans =
Birdhouse
```

There is a difference between these two methods of concatenating, however, if there are leading or trailing blanks in the strings. The method of using the square brackets will concatenate the strings, including all leading and trailing blanks.

```
>> str1 = 'xxx ';
>> str2 = ' yyy';
>> [str1 str2]
ans =
xxx   yyy
>> length(ans)
ans =
12
```

The strcat function, however, will remove trailing blanks (but not leading blanks) from strings before concatenating. Note that in these examples, the trailing blanks from str1 are removed, but the leading blanks from str2 are not.

```
>> strcat(str1,str2)
ans =
xxx   yyy
>> length(ans)
ans =
9
>> strcat(str2,str1)
ans =
yyyxxx
>> length(ans)
ans =
9
```

The function strcat will concatenate vertically, meaning that it will create a column vector of strings (or, in other words, a matrix of characters).

```
>> strvcat(first,last)
ans =
Bird
house
>> size(ans)
ans =
2   5
```

Note that strvcat will pad with extra trailing blanks automatically, in this case to make both strings have a length of 5.

We have seen already that the char function can be used to convert from an ASCII code to a character, such as the following example:

```
>> char(97)
ans =
a
```

The char function can also be used to create a matrix of characters. When using the char function to create a matrix, it will automatically pad the strings within the rows with trailing blanks as necessary so that they are all the same length, just like strvcat.

```
>> clear greetmat
>> greetmat = char('Hello', 'Goodbye')
greetmat =
Hello
Goodbye
>> size(greetmat)
ans =
2   7
```

### PRACTICE 7.2

Create the following string variables:

```
v1 = 'Mechanical';
v2 = 'Engineering';
```

Then, get the length of each string. Create a new variable v3, which is a subsetting of v2 that stores just 'Engineer'. Create a matrix consisting of the values of v1 and v2 in separate rows.

### 7.2.2 Creating customized strings

There are several built-in functions that create customized strings, including blanks and sprintf.

The blanks function will create a string consisting of n blank characters (which are kind of hard to see!!). However, in MATLAB, if the mouse is moved to highlight the result in ans, the blanks can be seen.

```
>> blanks(4)
ans =
```

```
>> length(ans)
ans =
4
```

It is usually most useful to use this function when concatenating strings, and a number of blank spaces is desired in between. For example, this will insert five blank spaces in between the words:
