# # Exception Handling

Exceptions can be handled at runtime by enclosing statements that might generate an exception inside an @try block, whose general format is as follows:

```
@try
    programStatement 1
@catch (exception)
    programStatement 2
@catch (exception)
    ...
@finally
    programStatement n
```

If an exception is thrown by programStatement 1, the @catch blocks that follow will be tested (in order) to see if the corresponding exception matches the one that was thrown. If it does, the corresponding programStatement will be executed. Whether or not an exception is thrown and caught, the @finally block, if supplied, will be executed.

# ## Preprocessor

The preprocessor analyzes the source file before the compiler proper sees the code. Here is what the preprocessor does:

+   1. It replaces trigraph sequences by their equivalents (refer to the section “Compound Statements”).
+   2. It joins any lines that end with a backslash character (\) together into a single line.
+   3. It divides the program into a stream of tokens.
+   4. It removes comments, replacing them by a single space.
+   5. It processes preprocessor directives (see the section “Preprocessor Directives”) and expands macros.

# ## Trigraph Sequences

To handle non-ASCII character sets, the following three-character sequences (called *trigraphs*) are recognized and treated specially wherever they occur inside a program (as well as inside character strings):

| Trigraph | Meaning |
| :--- | :--- |
| ??= | # |
| ??( | [ |
| ??) | ] |