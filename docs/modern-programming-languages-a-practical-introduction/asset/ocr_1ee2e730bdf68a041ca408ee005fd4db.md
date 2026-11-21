# ## 17.7 Finally

There is one last part to the syntax of the `try` statement: the optional `finally` block. Here, as promised, is the full syntax for the `try` statement:

```
<try-statement> ::= <try-part> <catch-parts>
                      | <try-part> <catch-parts> <finally-part>
                      | <try-part> <finally-part>
<try-part>      ::= try <compound-statement>
<catch-parts>   ::= <catch-part> <catch-parts> | <catch-part>
<catch-part>    ::= catch (<type> <variable-name>) <compound-statement>
<finally-part>  ::= finally <compound-statement>
```

If the `<try-part>` finishes without getting an exception, the `<finally-part>` is executed. If the `<try-part>` throws an exception that is caught by one of the `<catch-parts>`, the `<finally-part>` is executed (after the `<catch-part>`). If the `<try-part>` throws an exception that is not caught by any of the `<catch-parts>`, the `<finally-part>` is executed (before the statement terminates with an uncaught exception). In short, the `<finally-part>` is always executed when the `<try-statement>` is finished, no matter what else happens.

A `finally` block is used for cleanup operations: code that absolutely must be executed at the end of the `try` statement. Suppose you want to open a file, work with it, and then close it. You might write a sequence of method calls like this:

```
file.open();
workWith(file);
file.close();
```

(These are not real Java API calls.) Suppose something goes wrong inside the `workWith` method, so that it throws an exception (and does not catch it). Then the final statement, `file.close()`, is never executed. This can be a serious problem. To absolutely guarantee that the file is closed, you would use a `try` block with a `finally` clause, like this:

```
file.open();
try {
  workWith(file);
} finally {
  file.close();
}
```

Often, a `finally` block is used in combination with `catch` blocks, like this: