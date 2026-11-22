# # Identifiers

Identifiers are words. They can be reserved words, keywords, predefined identifiers, quoted identifiers, user-defined variables, subroutines, or user-defined types. Reserved words and keywords change from Oracle Database point release to point release, and there's no accurate source for a complete list. You can find reserved words and keywords in Appendix H, built-in SQL functions in Appendix C, and built-in PL/SQL functions in Appendix D.

# ## Reserved Words and Keywords

Both reserved words and keywords are lexical units that provide basic tools for building programs. For example, you use the NOT reserved word as a negation in comparison operations, and use the NULL keyword to represent a null value or statement. You cannot use these words when defining your own programs and data types.

# ## Predefined Identifiers

Oracle Database 12c (and some recent releases prior to it) provides a STANDARD package, and it globally grants access to the package through a public grant. The STANDARD package defines the built-in functions found in Appendix C. It also contains the definitions for standard data types and errors.

You should be careful to not override any predefined identifiers by creating user-defined identifiers with the same names. This happens any time you define a variable that duplicates a component from the STANDARD package, just as you can define a variable in a nested PL/SQL block that overrides the containing block variable name.

# ## Quoted Identifiers

Oracle Database 11g forward enables you to use quoted identifier delimiters to build identifiers that would otherwise be disallowed because of symbol reuse. Quoted identifiers can include any printable characters, including spaces. However, you cannot embed doubled quotes inside identifiers. The maximum size of a quoted identifier is 30 characters.

You can also use quoted identifiers to leverage reserved words and keywords. Although this is allowed, it is strongly discouraged by Oracle. For example, the following program creates a quoted identifier “End”, which is a case-insensitive reserved word:

```
SQL> DECLARE
2    "End" NUMBER := 1;
3  BEGIN
4    dbms_output.put_line('A quoted identifier End '||'|"End"|' );
5  END;
6  /
```

Again, while this is possible, you should avoid it!

# ## User-Defined Variables, Subroutines, and User-Defined Data Types

You create identifiers when you define program components. User-defined data types can be defined in SQL as schema-level data types, or in PL/SQL blocks. User-defined identifiers must be less than 30 characters and start with a letter; and they can include a $, #, or _. They cannot contain punctuation, spaces, or hyphens.

Anonymous block identifiers are only accessible inside a block or nested block. When you define identifiers in functions and procedures, they are accessible based on their implementation