# The syntactic points to note:

+   - The swtich keyword acts as an operator. The measurement variable in the example and the pattern-matching block (the code between the braces) are the operands.
+   - Each line in the pattern-matching block comprises a pattern and an expression to evaluate as the result. The character sequence => separates the two elements.
+   - Each pattern/expression pair is separated by a comma. There is no break statement.
+   - The patterns follow the same syntax described for those in if statements described earlier.
+   - The expression to the right of => is evaluated if the pattern matches the first operand of the switch operator.
+   - The swtich expression must catch every possible value that can be found in the first operand. At runtime, if there is no matching pattern for the operand, you'll receive the error message "The switch expression does not handle all possible values of its input type (it is not exhaustive)". You can use the underscore character as a catchall that matches any cases not previously handled.

switch expressions also support a range of cases that are not available to switch statements. You'll see many examples of these as you proceed through this book.

# To use a switch expression

+   1. Return to the SwitchStatement solution you worked on in the previous exercise.
+   2. Find the CopyOne method. It currently looks like this:

```
private void CopyOne(char current)
{
    switch (current)
    {
        case '<':
            target.Text += "&lt;";
            break;
        case '>':
            target.Text += "&gt;";
            break;
        Case '&':
            target.Text += "&amp;";
            break;
        case '"':
            target.Text += "&quot;";
            break;
        case '\'':
            target.Text += "&#39;";
            break;
        default:
            target.Text += current;
            break;
    }
}
```