The switch structure uses four new keywords:

+   - The keyword **switch** starts the structure and is followed immediately by a test expression (called the **switch expression**) enclosed in parentheses.
+   - The keyword **case** is followed by one of the possible values that might equal the switch expression. A colon follows the value. The entire expression—for example, `case 1:`—is a case label. A case label identifies a course of action in a switch structure. Most switch structures contain several case labels.
+   - The keyword **break** usually terminates a switch structure at the end of each case. Although other statements can end a case, break is the most commonly used.
+   - The keyword **default** optionally is used prior to any action that should occur if the test expression does not match any case.

The switch structure shown in Figure 4-19 begins by evaluating the year variable. If year is equal to the first case label value, which is 1, then the statement that displays "Freshman" executes. The break statement causes a bypass of the rest of the switch structure, and execution continues with any statement after the closing curly brace of the switch structure.

If the year variable is not equivalent to the first case label value of 1, then the next case label value is compared, and so on. If the year variable does not contain the same value as any of the case label expressions, then the default statement or statements execute.

In C#, an error occurs if you reach the end point of the statement list of a switch section. For example, the following code is not allowed because when the year value is 1, "Freshman" is displayed, and the code reaches the end of the case.

```
switch(year)
{
    case 1:
        Console.WriteLine("Freshman");
    case 2:
        Console.WriteLine("Sophomore");
        break;
}
```

This code is invalid because the end of the case is reached after "Freshman" is displayed.

Not allowing code to reach the end of a case is known as the "no fall through rule." In several other programming languages, such as Java and C++, when year equals 1, both "Freshman" and "Sophomore" would be displayed. However, falling through to the next case is not allowed in C#.

A switch structure does not need to contain a default case. If the test expression in a switch does not match any of the case label values,

Instead of break, you can use a return statement or a throw statement to end a case. You learn about return statements in the chapter Introduction to Methods and throw statements in the chapter Exception Handling.

The governing type of a switch statement is established by the switch expression. The governing type can be sbyte, byte, short, ushort, int, uint, long, ulong, char, string, or an enum type. You learned about enum types in Chapter 2.