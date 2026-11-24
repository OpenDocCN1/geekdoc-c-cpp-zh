Continuing with the last example, you could enclose the entire thing in single quotation marks, and then escape the apostrophe (which is the same character) by preceding it with a backslash, like this:

```
'Mary\'s dog said "Woof".'
```

Or you could enclose the entire thing in double quotation marks, and escape the quotation marks embedded with the string, like this:

```
"Mary's dog said \"Woof\"."
```

Another common use of the backslash is to use it and \n (\n) to add a newline character (also called a line break) on the screen where a user is viewing it (the user being anyone who uses the app you wrote). For example, this string

```
"The old pond\nA frog jumped in,\nKerplunk!"
```

would look like this when displayed to a user:

```
The old pond
A frog jumped in,
Kerplunk!
```

Each \n was converted to a line break.

# # Booleans

A third data type in Python isn't exactly a number or a string. It's called a *Boolean* (named after a mathematician named George Boole), and it can be one of two values: True or False.

In Python code, people store True and False values in *variables* (placeholders in code that we discuss later in this chapter) using a format similar to this:

```
x = True
```

or perhaps this:

```
x = False
```

> > You know True and False are Boolean here because they are not enclosed in quotation marks (as a string would be) and are not numbers. Also, the *initial cap* is required. In other words, the Boolean values True and False must be written as shown.