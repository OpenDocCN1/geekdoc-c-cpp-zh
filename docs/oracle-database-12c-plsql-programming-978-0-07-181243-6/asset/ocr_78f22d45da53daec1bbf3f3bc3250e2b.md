You can use the TO_CHAR(date_variable, 'MON-DD-YYYY') function to view the fully qualified date. These behaviors in PL/SQL mirror the behaviors in Oracle SQL.

# Comments

You can enter single- or multiple-line comments in PL/SQL. You use two dashes to enter a single-line comment, and the /* and */ delimiters to enter a multiple-line comment. A single-line comment is entered as follows:

```
-- This is a single-line comment.
```

A multiple-line comment is entered as follows:

```
/* This is a multiple-line comment. Style and indentation should follow your company standards. */
```

Planned comments are straightforward, but you can introduce errors when you comment out code to test or debug your programs. The biggest problem occurs when you comment out all executable statements from a code block. This will raise various parsing errors because every code block must have at a minimum one statement, as discussed in the “Block Structure” section of Chapter 3. The other problem frequently introduced with single-line comments arises from placing them before either a statement terminator (a semicolon) or an ending block keyword. This also raises a parsing error when you try to run or compile the program unit.

NOTE Compilation in PL/SQL programs can mean attempting to run an anonymous block program or creating a stored program unit. In both cases, you are parsing the program into PL/SQL p-code. PL/SQL runs the p-code.

This section has presented the valid characters and symbols in the language. It has also explained that delimiters, identifiers, literals, and comments are lexical units.

# Review Section

This section has described the following points about character and lexical units:

+   - Lexical units are the basic building blocks in programming languages, and they can be delimiters, identifiers, literals, or comments.
+   - You can develop lexical units by combining valid characters and symbols.
+   - Lexical delimiters are symbols or symbol sets that identify string literals and provide assignment, association, concatenation, comparison, math, and statement controls.
+   - The STANDARD package provides predefined identifiers.
+   - You can create user-defined identifiers, such as data type and variable names, that don't conflict with keywords or reserved words.
+   - You can create quoted identifiers by using double quotes to delimit words that may duplicate keywords and reserved words.
+   - You can create single- and multiple-line comments.