therefore it assumes the entire
line as the directive and does not require a semicolon (;) at its end. If you append
a semicolon character (;) at the
end, it will also be appended in all occurrences within the body of the program
that the preprocessor replaces.

```
31.4159
// radius
```

# Declared constants
(const)

With the const prefix you can declare constants with a specific type in the
same way as you would do with a
variable:

```
const int pathwidth = 100;
const char tabulator = '\t';
```

Here, pathwidth and tabulator are two typed constants. They are treated just
like regular variables except that
their values cannot be modified after their definition.