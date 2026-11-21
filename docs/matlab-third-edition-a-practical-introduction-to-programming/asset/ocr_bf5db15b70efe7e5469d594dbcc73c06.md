# QUICK QUESTION!

What would happen if you use the %d conversion character, but you're trying to print a real number?

Note that if you want exponential notation, this is not the correct way to get it; instead, there are conversion characters that can be used. Use the help browser to see this option, as well as many others!

# Answer

MATLAB will show the result using exponential notation

```
>> fprintf('%d\n', 1234567.89)
1.234568e+006
```

There are many other options for the format string. For example, the value being printed can be left-justified within the field width using a minus sign. The following example shows the difference between printing the integer 3 using %5d and using %-5d. The x's below are used to show spacing.

```
>> fprintf('The integer is xx%5dx and xx%-5dx\n',3,3)
The integer is xx 3xx and xx3 xx
```

Also, strings can be truncated by specifying 'decimal places':

```
>> fprintf('The string is %s or %.2s\n', 'street', 'street')
The string is street or st
```

There are several special characters that can be printed in the format string in addition to the newline character. To print a slash, two slashes in a row are used, and also to print a single quote, two single quotes in a row are used. Additionally, '\t' is the tab character.

```
>> fprintf('Try this out: tab\b quote '' slash \\ \n')
Try this out: tab quote ' slash \
```

# 3.3.2.1 Printing Vectors and Matrices

For a vector, if a conversion character and the newline character are in the format string, it will print in a column regardless of whether the vector itself is a row vector or a column vector.

```
>> vec = 2:5;
>> fprintf('%d\n', vec)
2
3
4
5
```

Without the newline character, it would print in a row, but the next prompt would appear on the same line:

```
>> fprintf('%d', vec)
2345>
```