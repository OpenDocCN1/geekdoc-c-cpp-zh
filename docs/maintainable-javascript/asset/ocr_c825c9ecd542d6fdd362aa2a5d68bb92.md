```
// if you made it here, then all security checks passed
allowed();
}

// Bad: this should be a multiline comment
// What you want to do is determine if the condition is true
// and only then allow the user in. The condition is calculated
// using several different functions and may change during the
// lifetime of the session.
if (condition) {
    // if you made it here, then all security checks passed
    allowed();
}
```

For single-line comments at the end of a line, ensure that there is at least one indentation level between the end of the code and the beginning of the comment:

```
// Good
var result = something + somethingElse; // somethingElse will never be null

// Bad: Not enough space between code and comment
var result = something + somethingElse;// somethingElse will never be null
```

The only acceptable time to have multiple single-line comments on successive lines is to comment out large sections of code. Multiline comments should not be used for this purpose:

```
// Good
// if (condition){
//     doSomething();
//     thenDoSomethingElse();
// }
```

# # Multiline Comments

Multiline comments should be used to document code that requires more explanation. Each multiline comment should have at least three lines:

+   1. The first line contains only the `/*` comment opening. No further text is allowed on this line.
+   
+   2. The next line or lines have a `*` aligned with the `*` in the first line. Text is allowed on these lines.
+   
+   3. The last line has the `*/` comment opening aligned with the preceding lines. No other text is allowed on this line.

The first line of multiline comments should be indented to the same level as the code it describes. Each subsequent line should have the same indentation plus one space (for proper alignment of the `*` characters). Each multiline comment should be preceded by one empty line.