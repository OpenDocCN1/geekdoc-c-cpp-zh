lines and are commonly used for longer explanations and docstrings. Here is an example:

# Code 2.7 Illustration of double quotes in Python

```
"""
This is a multiline
comment. It can span
multiple lines.
"""
```

You can also use triple single quotes to create a multiline comment:

# Code 2.8 Illustration of single quotes in Python

```
'''
This is also a
multiline comment. It
can also span multiple
lines.
'''
```

Both triple quotes (single or double) can be used to create a multiline comment in Python. The advantage of using triple quotes is that you can create a multiline comment even if it contains multiple lines of the same type of quote character.

# 2.6 Docstrings

In Python, a docstring is a string literal that appears as the first statement in a module, function, class, or method definition. It is used to provide documentation for the code, and can be accessed using the built-in help() function or the __doc__ attribute. Docstrings are enclosed in triple quotes (either single or double) and are typically written in plain text, but can also include markdown formatting.

It is a good practice to include a docstring in any function or class you write, as it makes your code more readable and user-friendly.

Here is an example of a simple Python function with a docstring: