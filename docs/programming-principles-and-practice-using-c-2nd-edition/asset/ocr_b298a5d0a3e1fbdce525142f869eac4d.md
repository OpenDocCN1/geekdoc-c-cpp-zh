# ## A.2.6 The pointer literal

There is only one _pointer literal_: the null pointer, nullptr. For compatibility, any constant expression that evaluates to 0 can also be used as the null pointer. For example:

```
t* p1 = 0; // OK: null pointer
int* p2 = 2-2; // OK: null pointer
int* p3 = 1; // error: 1 is an int, not a pointer
int z = 0;
int* p4 = z; // error: z is not a constant
```

The value 0 is implicitly converted to the null pointer.

In C++ (but not in C, so beware of C headers), NULL is defined to mean 0 so that you can write:

```
int* p4 = NULL; // (given the right definition of NULL) the null pointer
```

# ## A.3 Identifiers

An _identifier_ is a sequence of characters starting with a letter or an underscore followed by zero or more (uppercase or lowercase) letters, digits, or underscores:

```
int foo_bar; // OK
int fooBar; // OK
int foo bar; // error: space can't be used in an identifier
int foo$bar; // error: $ can't be used in an identifier
```

Identifiers starting with an underscore or containing a double underscore are reserved for use by the implementation; don't use them. For example:

```
int _foo; // don't
int foo_bar; // OK
int foo__bar; // don't
int foo_; // OK
```

# ## A.3.1 Keywords

_Keywords_ are identifiers used by the language itself to express language constructs.