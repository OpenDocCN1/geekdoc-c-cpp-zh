# Programming Style and the if Statement

Even though if statements usually span more than one line, they are technically one long statement. For instance, the following if statements are identical except in style:

```
if (x < 1000)
    cout << "The number is out of range.\n";
```

```
if (x < 1000) cout << "The number is out of range.\n";
```

The first of these two if statements is considered to be better style because it is easier to read. By indenting the conditionally executed statement or block of statements you are telling it to stand out visually. This way you can tell at a glance what part of the program the if statement executes. This is a standard way of writing if statements and is the method you should use. Here are two important style rules you should adopt for writing if statements:

+   * The conditionally executed statement(s) should begin on the line after the if statement.

+   * The conditionally executed statement(s) should be indented one "level" from the if statement.

![](bbox=[0.04, 0.58, 0.1, 0.62])

NOTE: In most editors, each time you press the tab key you are indenting one level.

# Three Common Errors to Watch Out For

When writing if statements, there are three common errors you must watch out for.

+   1. Misplaced semicolons

+   2. Missing braces

+   3. Confusing = with ==