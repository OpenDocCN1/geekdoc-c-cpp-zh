What if we had wanted to input three characters from the input line, where one was a blank? With the extraction operator, it’s not possible. Whitespace characters such as blanks are skipped over.

The istream data type provides a second way in which to read character data, in addition to the >> operator. You can use the get function, which inputs the very next character in the input stream without skipping any whitespace characters. The function call looks like this:

```
cin.get(someChar);
```

The get function is associated with the istream data type, and you must use dot notation to make a function call. (Recall that we used dot notation in Chapter 3 to invoke certain functions associated with the string type. Later in this chapter we explain the reason for dot notation.) To use the get function, you give the name of an istream variable (here, cin), then a dot (period), and then the function name and argument list. Notice that the call to get uses the syntax for calling a void function, not a value-returning function. The function call is a complete statement; it is not part of a larger expression.

The effect of this function call is to input the next character waiting in the stream—even if it is a whitespace character like a blank—and store it into the variable someChar. The argument to the get function must be a variable, not a constant or arbitrary expression; we must tell the function where we want it to store the input character.

The following program demonstrates the use of the get function to read three characters and store them in three different places.

![](bbox=[0.21, 0.47, 0.98, 0.77])

Here is the output, with user input highlighted:

![](bbox=[0.21, 0.83, 0.98, 0.94])