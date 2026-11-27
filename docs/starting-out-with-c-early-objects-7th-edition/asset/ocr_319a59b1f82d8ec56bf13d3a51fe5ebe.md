the square template will work with any user-defined class type that overloads the operator *. Errors will result if square is used with types that do not support the operator *.

Always remember that templates will only work with types that support the operations used by the template. For example, a class can only be used with a template that applies the relational operators such as <, <=, >, and >= to those operators if the class overloads those operators.

For example, because the string class overloads all the relational operators, it can be used with template functions that compute minimum or an array of items. Investigate this further.

Program 16-8