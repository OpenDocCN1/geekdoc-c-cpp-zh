Note that these operators also work for numbers and are defined differently for numbers. In a programming language, whenever the same item has two different definitions, the term given to that practice is “overloading.” Thus, in python (and in some other programming languages), the + sign is overloaded to have two separate meanings. (This is common in English. For example, the verb “to sign” can either mean to write one’s signature, or to communicate an idea in sign language.) The computer determines which of the two meanings to use by looking at the two items being “added.” If both items are strings, python does string concatenation. If both are numbers, python adds. If one item is a string and the other is a number, python gives an error.

Alternatively, for repeated string concatenation, exactly one of the two items being multiplied must be a string and the other must be a non-negative integer. If both items are numbers, regular multiplication occurs and if both items are strings, an error occurs. The following examples clarify these rules:

```
print("Happy " + "Birthday!")
print(3 + 4)
print("3" + "4")
print(3*3+"4")
print("3"*4)
print(3*"4")
print("3"*4)
print("7 will not talk in class.\n"*3)
```

If we save this segment in a .py file and run it, the output is as follows:

```
Happy Birthday!
7
3 + 4
34
12
444
3333
I will not talk in class.
I will not talk in class.
I will not talk in class.
```

The following statements each cause an error:

```
print(3+"4")
print("3"+4)
print("me"*"you")
```

The errors are as follows:

+   - TypeError: unsupported operand type(s) for +: 'int' and 'str'
+   - TypeError: Can't convert 'int' object to str implicitly
+   - TypeError: can't multiply sequence by non-int of type 'str'