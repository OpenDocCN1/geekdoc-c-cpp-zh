Note that the backslash doesn't appear in the final string. To print a backslash character, you'll need to escape it with another backslash:

```
In [66]: print('I don\'t have an apple\\banana.')
I don't have an apple\banana.
```

Table 7-6 lists some useful escape sequences and their result.

| Escape sequence | Result |
| --- | --- |
| \' | Single quote (') |
| \" | Double quote (") |
| \\ | Backslash (\) |
| \a | Ring ASCII bell (such as print('\\a') in Windows 10) |
| \n | ASCII linefeed (newline) |
| \r | ASCII carriage return |
| \t | ASCII tab |

For the full list of escape sequences, visit the documentation at https://docs.python.org/3/reference/lexical_analysis.html.

# Raw Strings

Raw strings don't recognize escape sequences. These are helpful when you need to deal with lots of backslashes, such as in a Windows path name. In a normal string, you must escape backslashes with the \\ escape sequence, which can become awkward:

```
In [67]: print('C:\\Users\\hanna\\anaconda3\\envs')
C:\\Users\\hanna\\anaconda3\\envs
```

With a raw string, what you see is what you get. To use one, just add an r prefix to the string, before the first quotation mark:

```
In [68]: print(r'C:\Users\hanna\anaconda3\envs')
C:\Users\hanna\anaconda3\envs
```

# Operator Overloading

Python can apply context to certain operators depending on whether they're used with numbers or strings. An operator doing different things on different data types is known as operator overloading. That sounds bad, but it's not. To see an example, enter the following code:

```
In [69]: "Hello, " + 'world!'
Out[69]: 'Hello, world!'
```