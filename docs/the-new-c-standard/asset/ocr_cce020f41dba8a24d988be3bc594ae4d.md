1602 The special case of an unnamed parameter of type void as the only item in the list specifies that the function has no parameters.

# Commentary

The base document had no special syntax for specifying a function declaration that took no parameters. The convention used to specify this case was an empty parameter list. However, an empty parameter list was also used to indicate another convention (which is codified in the standard), a function declaration that provided no information about the arguments it might take (although it might take one or more). Use of the keyword void provides a means of explicitly calling out the case of a function taking no parameters (had C90 specified that an empty parameter list denoted a function taking no parameters, almost every existing C program would have become non standards conforming).

# C90

The C90 Standard was reworded to clarify the intent by the response to DR #157.

# Other Languages

Strongly typed languages treat a function declared with no parameters as a function that does not take any arguments, and they sometimes (e.g., Pascal) require the empty parentheses to be omitted from the function call. Other languages vary in their handling of this case.

# Example

```
typedef void Void;

extern int f(Void);

int f(Void)
{ /* ... */ }
```

1603 If, in a parameter declaration, a single typedef-name in parentheses is taken to be an abstract declarator that specifies a function with a single parameter, not as redundant parentheses around the identifier for a declarator: an identifier can be treated as a typedef name or as a parameter name, it shall be taken as a typedef name.

# Commentary

This is a requirement on the implementation. It is an edge case of the language definition. In:

```
typedef int T;
int f(int (*T));
```

f is declared as function returning int, taking a single parameter of type pointer to function returning int and taking a parameter of type T. Without the above rule it could also be interpreted as function returning int, taking a single parameter of type pointer to int, with redundant parentheses around the identifier T.

Wording changes to C90, made by the response to DR #009, were not made to the text of C99 (because the committee thought that forbidding implicit types would eliminate this problem, but an edge case still remained). The response to DR #249 agreed that these changes should have been made and have now been made.

In the following declaration of WG14_N852 the identifier what is treated as a typedef name and violates the constraint that a function not return a function type.

```
typedef int what;
WG14_N852(int (what)(int)); /* Constraint violation. */
```

The case of empty parentheses is discussed elsewhere.