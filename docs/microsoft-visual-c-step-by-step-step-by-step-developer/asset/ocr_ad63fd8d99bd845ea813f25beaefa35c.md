+   3. Remove the entire switch statement and replace it with the switch expression shown in the following code in bold:

```
private void copyOne(char current)
{
    target.Text += current switch
    {
        '<' => "&lt;",
        '>' => "&gt;",
        '&' => "&amp;",
        '"' => "&quot;",
        '\'' => "&#39;",
        '\\' => "&#92;",
        _ => current
    };
}
```

This switch expression performs pattern matching to determine the value to append to the output displayed on the screen. Notice that the catchall case at the end uses an underscore character (_) as the pattern to match. Also, don't forget to add the semicolon to the end of the statement.

This expression is more concise and readable than the switch statement used previously.

+   4. On the Debug menu, select Start Debugging.

+   5. Type the following text into the upper box:

```
inRange = (lo <= number) && (hi >= number);
```

+   6. Select Copy. Then verify that the program functions exactly as before.

+   7. Return to Visual Studio and stop debugging.

# Summary

In this chapter, you learned about Boolean expressions and variables. You saw how to use Boolean expressions with if and switch statements to make decisions in your programs, and you combined Boolean expressions by using the Boolean operators.

+   If you want to continue to the next chapter, keep Visual Studio 2022 running and turn to Chapter 5, “Using compound assignment and iteration statements.”

+   If you want to exit Visual Studio 2022 now, on the File menu, select Exit. If you see a Save dialog, select Yes and save the project.