commonly used type cast expression, so it is
the one we will primarily use in this book.
Additional information on type casts is
contained in Appendix I, which can be found
on the CD accompanying your textbook.

# C-style and Prestandard C++ Type Cast Expressions

C++ also supports two older methods of creating
type cast expressions: the C-style form and the
prestandard C++ form. The C-style cast places the
data type to be converted to, enclosed in
parentheses, in front of the operand whose value
is to be converted. Here are three examples:

```
cost << (int) 2.6;    // Display integer 2
intVal = (int)number; // Assign intVal the
                      // number, converted to an
                      // int
books/books = months; // Converts a copy of the
                      // stored in books to a
                      // double before performing the
                      // operation
```

Because the typecast operator appears in
parentheses preceding the operand, this form of
type cast notation is called prefix notation.

The prestandard C++ form of the type cast
expression also places the data type to be
converted to before the operand whose value is
to be converted, but it places the parentheses
around the data type instead of the operand.
Here are the same three examples as they
would be written using the prestandard C++ form
of type casting.

```
cost << int(2.6);
intVal = int(number);
```