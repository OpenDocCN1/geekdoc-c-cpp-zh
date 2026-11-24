Input file:

```
333-55-3456 Clara Jones Jacoby
```

Output:

```
Clara Jones Jacoby 333-55-3456
Jacoby, Clara Jones 333-55-3456
Jacoby, Clara J. 333-55-3456
Clara J. Jacoby
```

# Testing and Debugging

An important part of implementing a program is testing it (checking the results). By now you should realize that there is nothing magical about the computer. It is infallible only if the person writing the instructions and entering the data is infallible. Don’t trust the computer to give you the correct answers until you’ve verified enough of them by hand to convince yourself that the program is working.

From here on, these “Testing and Debugging” sections offer tips on how to test your programs and what to do if a program doesn’t work the way you expect it to work. But don’t wait until you’ve found a bug to read the “Testing and Debugging” sections—it’s much easier to prevent bugs than to fix them.

When testing programs that receive data values from a file as input, it’s possible for input operations to fail. And when input fails in C++, the computer doesn’t issue a warning message or terminate the program. Instead, the program simply continues executing, ignoring any further input operations on that file. The two most common reasons for input failure are invalid data and the end-of-file error.

An end-of-file error occurs when the program has read all of the input data available in the file and needs more data to fill the variables in its input statements. It might be that the data file simply was not prepared properly. Perhaps it contains fewer data items than the program requires. Or perhaps the format of the input data is wrong. Leaving out whitespace between numeric values, for instance, is guaranteed to cause trouble.

As an example, suppose we want a data file to contain three integer values: 25, 16, and

```
2516 42
```

and this code:

```
inFile >> i >> j >> k;
```

The first two input operations use up the data in the file, leaving the third with no data to read. The stream inFile enters the fail state, so it isn’t assigned a new value and the computer quietly continues executing at the next statement in the program.