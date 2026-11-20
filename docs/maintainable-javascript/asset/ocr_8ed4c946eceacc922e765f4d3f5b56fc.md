# # JavaScript Style Guide

Programming language style guides are important for the long-term maintainability of software. This guide is based on the Code Conventions for the Java Programming Language and Douglas Crockford's Code Conventions for the JavaScript Programming Language. Modifications have been made due to my personal experience and preferences.

# ## Indentation

Each indentation level is made up of four spaces. Do not use tabs.

```
// Good
if (true) {
    doSomething();
}
```

# ## Line Length

Each line should be no longer than 80 characters. If a line goes longer than 80 characters, it should be wrapped after an operator (comma, plus, etc.). The following line should be indented two levels (eight characters).

```
// Good
doSomething(argument1, argument2, argument3, argument4,
    argument5);

// Bad: Following line only indented four spaces
doSomething(argument1, argument2, argument3, argument4,
argument5);

// Bad: Breaking before operator
doSomething(argument1, argument2, argument3, argument4
    , argument5);
```