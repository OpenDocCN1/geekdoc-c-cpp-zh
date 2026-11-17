# Indentation

Python is one of the programming languages out there where white space, especially the space at the beginning of each line of code is important. By using indentation, you can group together blocks, or statements that belong together. As a rule of thumb, see to it that you are using the same indentation when you are working on similar statements. Also remember that using the wrong indentation can make your code prone to error. Take a look at this example:

```
i = 5

# Error below! Notice a single space at the start of the line
 print('Value is', i)
print('I repeat, the value is', i)
```

When you run this code, you will get this result:

```
File "whitespace.py", line 3
    print('Value is', i)
    ^
IndentationError: unexpected indent
```

Python recommend that you use four spaces for your indentations. Typical good text editors will do this for you. As long as you are consistent with the spaces that you are using, you will be able to avoid unexpected results in your code.

Now that you know the basics, you can now start learning the more interesting stuff!