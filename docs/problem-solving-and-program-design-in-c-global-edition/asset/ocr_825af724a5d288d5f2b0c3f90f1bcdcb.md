# User-Defined Identifiers

We choose our own identifiers (called _user-defined identifiers_) to name memory cells that will hold data and program results and to name operations that we define (more on this in Chapter 3). The first user-defined identifier in Fig. 2.1, RMS_PER_MILE, is the name of a constant macro.

You have some freedom in selecting identifiers. The syntax rules and some valid identifiers follow. Table 2.2 shows some invalid identifiers.

+   1. An identifier must consist only of letters, digits, and underscores.
+   2. An identifier cannot begin with a digit.
+   3. A C reserved word cannot be used as an identifier.
+   4. An identifier defined in a C standard library should not be redefined.*

# Valid Identifiers

```
letter_1, letter_2, inches, cent, CENT_PER_INCH, Hello, variable
```

Although the syntax rules for identifiers do not place a limit on length, some ANSI C compilers do not consider two names to be different unless there is a variation within the first 31 characters. The two identifiers

```
per_capita_meat_consumption_in_1980
per_capita_meat_consumption_in_1995
```

would be viewed as identical by a C compiler that considered only the first 31 characters to be significant.

Table 2.3 lists the category of each identifier appearing in the main function of Fig. 2.1.

| Invalid Identifier | Reason Invalid |
| :--- | :--- |
| `1letter` | begins with a letter |
| `double` | reserved word |
| `int` | reserved word |
| `TWO*FOUR` | character * not allowed |
| `joe's` | character ' not allowed |