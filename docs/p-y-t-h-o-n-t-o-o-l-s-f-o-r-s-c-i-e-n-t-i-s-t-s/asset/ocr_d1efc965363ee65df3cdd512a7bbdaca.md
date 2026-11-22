To print the string in reverse, step backward one character at a time using -1:

```
In [96]: x[::-1]
Out[96]: 'NOTYTP'
```

# Membership Operators

The in and not in operators tell you whether a character or substring exists within a string. For example:

```
In [97]: 'e' in 'scientist'
Out[97]: True
```

```
In [98]: 'engineer' not in 'I am a scientist'
Out[98]: True
```

This functionality is useful with conditional statements, which we'll cover in more detail later. For example, if you'd like to know whether 'Waldo' is part of the string contained in the variable x, you could enter the following:

```
In [99]: x = "Here's Waldo!"
In [100]: if 'Waldo' in x:
    ...
    print("I found Waldo!")
I found Waldo!
```

# String Methods

A nice thing about data types is that they come with methods (a type of function) that helps you manipulate them. Methods represent actions that data types can perform. For example, although the in operator tells you that a character or substring is present, it doesn't tell you how many times it occurs. If you want to count number of occurrences, you can use the count() method.

To count the number of times lowercase “i” occurs in the string “I am a scientist.” enter the string (or a variable representing the string), followed by a dot ( . ) and the count() method with the character or substring you’re searching for in the parentheses:

```
In [101]: 'I am a scientist'.count('i')
Out[101]: 2
```

Python comes with a long list of string methods (see https://docs.python.org/3/library/stdtypes.html#string-methods/). Some of the more-used methods are listed in Table 7-7. You should replace text in bold with your specific string or substring. Text in italics is optional. For example, the start and end indexing options default to the starting and ending indexes of the string, respectively, if you choose to ignore them.