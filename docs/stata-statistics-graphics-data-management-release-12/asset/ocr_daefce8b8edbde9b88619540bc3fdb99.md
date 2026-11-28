# Description

The above functions have to do with

+   1. Displaying output at the terminal.
+   2. Reading and writing data in a file.

# Remarks

To display the contents of a scalar, vector, or matrix, it is sufficient merely to code the identity of the scalar, vector, or matrix:

```
: x

      1          2          3          4
1  .1369840784  .643220668  .5578016951  .6047949435
```

You can follow this approach even in programs:

```
function example()
{
    ...
    "i am about to calculate the result"
    ...
    "the result is"
    b
}
```

On the other hand, display() and printf() (see [M-5] display() and [M-5] printf()) will allow you to exercise more control over how the output looks.

Changing the subject: you will find that many I/O functions come in two varieties: with and without an underscore in front of the name, such as _fopen() and fopen(). As always, functions that begin with an underscore are generally silent about their work and return flags indicating their success or failure. Functions that omit the underscore abort and issue the appropriate error message when things go wrong.

# Reference

Gould, W. W. 2009. Mata Matters: File processing. Stata Journal 9: 599-620.

# Also see

[M-4] intro — Index and guide to functions