separation of formatted message and parameters, and frequently less source and binary code.

# Example:

```
string message = fmt::format("Answer
is {}.", 32);
```

# STRING SYNTAX FOR DESIGN FORMAT

The printf format string syntax is perhaps the most widely used among computer languages, and printf is inherited from C++. The printf syntax has the advantage of being well-known among programmers. However, it has a number of flaws in its current state:

+   - Many format specifiers, such as hh, h, l, j, and others, are solely used to communicate type information. They are unnecessary in type-safe formatting and would make specification and parsing excessively difficult.
+   - For user-defined types, there is no standard mechanism to expand the syntax.
+   - There are minor differences between various implementations. Some systems, for example, do not accept POSIX positional parameters.
+   - It’s impossible to use “percent” in a custom format specifier, such as for put time-like time formatting.

While it is feasible to fix these concerns while retaining a close similarity to the original printf format, this would