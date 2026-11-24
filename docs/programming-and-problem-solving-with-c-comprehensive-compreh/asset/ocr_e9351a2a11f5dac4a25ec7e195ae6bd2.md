title of this book using the literal string "Programming and Problem Solving with C++". Alternatively, we can declare a named constant called BOOK_TITLE that equals the same string and then use the constant name in the instruction. That is, we can use either

Named constant (symbolic constant) A location in memory, referenced by an identifier, that contains a data value that cannot be changed.

"Programming and Problem Solving with C++"

or

# BOOK_TITLE

in the instruction.

Using a literal value may seem easier than declaring a named constant and then referring to it. But, in fact, named constants make a program easier to read because they make the meaning clearer. Named constants also make it easier to change a program at a later time.

Here is the syntax template for a constant declaration:

# ConstantDeclaration

```
const DataType Identifier= LiteralValue;
```

Notice that the reserved word const begins the declaration, and an equal sign (=) appears between the identifier and the literal value.

The following are examples of constant declarations:

```
const string STARS = "********";
const char BLANK = ' ';
const string BOOK_TITLE = "Programming and Problem Solving with C++";
const string MESSAGE = "Error condition";
```

As we have done above, many C++ programmers capitalize the entire identifier of a named constant and separate the English words with an underscore. The idea is to let the reader quickly distinguish between variable names and constant