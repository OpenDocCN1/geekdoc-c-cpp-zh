# 2.1 BASIC SYNTAX

The syntax of a programming language is the set of rules that define the combinations of symbols that are considered to be correctly structured programs in that language. In this section, we will cover the basic syntax of C programming.

# Structure of a C Program

A typical C program consists of one or more functions, one of which must be named `main`. The `main` function serves as the starting point of the program. Here's the simplest possible C program:

C:

```
int main() {
    return 0;
}
```

This program does nothing but return an exit status of 0, which generally indicates that the program has run successfully.

# Comments

Comments are used to explain the code and improve its readability. They are ignored by the compiler. In C, there are two types of comments:

+   - Single-line comments, which start with `//`. Everything from the `//` to the end of the line is a comment.
+   - Multi-line comments, which start with `/*` and end with `*/`. Everything in between is a comment.

Here's an example: