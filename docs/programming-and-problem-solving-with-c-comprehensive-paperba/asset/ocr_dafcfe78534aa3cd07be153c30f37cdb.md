Now that we've seen how to declare variables in C++, let's look at how to declare constants.

# Constants

All single characters (enclosed in single quotes) and strings (enclosed in double quotes) are constants.

+   'A' 'g' "Howdy boys" "Please enter an employee number:"

In C++, as in mathematics, a constant is something whose value never changes. When we use the actual value of a constant in a program, we are using a literal value (or literal).

> Literal value Any constant value written in a program. Named constant (symbolic constant) A location in memory, referenced by an identifier, that contains a data value that cannot be changed.

An alternative to the literal constant is the named constant (or symbolic constant), which is introduced in a declaration statement. A named constant is just another way of representing a literal value. Instead of using the literal value in an instruction, we give it a name in a declaration statement, then use that name in the instruction. For example, we can write an instruction that prints the title of this book using the literal string "Programming and Problem Solving with C++". Alternatively, we can declare a named constant called BOOK_TITLE that equals the same string and then use the constant name in the instruction. That is, we can use either

```
"Programming and Problem Solving with C++"
```

or

```
BOOK_TITLE
```

in the instruction.

Using a literal value may seem easier than declaring a named constant and then referring to it. But, in fact, named constants make a program easier to read because they make the meaning clearer. Named constants also make it easier to change a program at a later time.

Here is the syntax template for a constant declaration:

# ConstantDeclaration

```
const DataType Identifier = LiteralValue;
```

Notice that the reserved word const begins the declaration, and an equal sign (=) appears between the identifier and the literal value.

The following are examples of constant declarations:

```
const string STARS = "************";
const char BLANK = ' ';
const string BOOK_TITLE = "Programming and Problem Solving with C++";
const string MESSAGE = "Error condition";
```

As we have done above, many C++ programmers capitalize the entire identifier of a named constant and separate the English words with an underscore. The idea is to let the reader quickly distinguish between variable names and constant names when they appear in the middle of a program.