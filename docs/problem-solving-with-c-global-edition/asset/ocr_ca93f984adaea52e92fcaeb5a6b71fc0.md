# The eof Member Function

Every input-file stream has a member function called eof that can be used to determine when all of the file has been read and there is no more input left for the program. This is the second technique we have presented for determining when a program has read everything in a file.

The letters eof stand for end of file, and eof is normally pronounced by saying the three letters e-o-f. The function eof takes no arguments, so if the input stream is called fin, then a call to the function eof is written

```
fin.eof()
```

This is a Boolean expression that can be used to control a while loop, a do-while loop, or an if-else statement. This expression is satisfied (that is, is true) if the program has read past the end of the input file; otherwise, the expression above is not satisfied (that is, is false).

Since we usually want to test that we are not at the end of a file, a call to the member function eof is typically used with a not in front of it. Recall that in C++ the symbol ! is used to express not. For example, consider the following statement:

```
if ( ! fin.eof() )
    cout << "Not done yet.";
else
    cout << "End of the file.";
```

The Boolean expression after the if means "not at the end of the file connected to fin." Thus, the if-else statement above will output the following to the screen:

Not done yet.

provided the program has not yet read past the end of the file that is connected to the stream fin. The if-else statement will output the following, if the program has read beyond the end of the file:

End of the file.

As another example of using the eof member function, suppose that the input stream in_stream has been connected to an input file with a call to open. Then the entire contents of the file can be written to the screen with the following while loop:

```
in_stream.get(next);
while ( ! in_stream.eof() )
{
    cout << next;
    in_stream.get(next);
}
```