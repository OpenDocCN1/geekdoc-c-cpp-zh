
## Understanding switch Statement Syntax

The syntax of a switch statement is as follows (switch, case, and default are keywords):

```
switch ( controllingExpression )
{
    case constantExpression :
        statements
        break;
    case constantExpression :
        statements
        break;
    ...
    default :
        statements
        break;
}
```

The controllingExpression is evaluated once. Control then jumps to the block of code identified by the constantExpression, whose value is equal to the result of the controllingExpression. (The identifier is called a case label.) Execution runs as far as the break statement, at which point the switch statement finishes and the program continues at the first statement after the closing brace of the switch statement. If none of the constantExpression values are equal to the value of the controllingExpression, the statements below the optional default label run.

> Note Each constantExpression value must be unique, so the controllingExpression will match only one of them. If the value of the controllingExpression does not match any constantExpression value and there is no default label, program execution continues with the first statement after the closing brace of the switch statement.

For example, you can rewrite the previous cascading if statement as the following switch statement:

```
switch ( day )
{
    case 0 :
        dayName = "Sunday";
        break;
    case 1 :
        dayName = "Monday";
        break;
    case 2 :
        dayName = "Tuesday";
        break;
    ...
    default :
        dayName = "Unknown";
        break;
}
```

## Following the switch Statement Rules

The switch statement is very useful, but unfortunately, you can’t always use it when you might like to. Any switch statement you write must adhere to the following rules:

- You can use switch only on primitive data types, such as int or string. With any other types (including float and double), you have to use an if statement.
- The case labels must be constant expressions, such as 42 or “42”. If you need to calculate your case label values at run time, you must use an if statement.
- The case labels must be unique expressions. In other words, two case labels cannot have the same value.
- You can specify that you want to run the same statements for more than one value by providing a list of case labels and no intervening statements, in which case the code for the final label in the list is executed for all cases in that list. However, if a label has one or more associated statements, execution cannot fall through to subsequent labels, and the compiler generates an error. For example:

```csharp
switch (trumps)
{
    case Hearts :
    case Diamonds :    // Fall-through allowed – no code between labels
        color = "Red";    // Code executed for Hearts and Diamonds
        break;
    case Clubs :
        color = "Black";
    case Spades :    // Error – code between labels
        color = "Black";
        break;
}
```

Note The break statement is the most common way to stop fall-through, but you can also use a return statement or a throw statement. The throw statement is described in Chapter 6, “Managing Errors and Exceptions.”

### switch Fall-Through Rules

Because you cannot accidentally fall through from one case label to the next if there is any intervening code, you can freely rearrange the sections of a switch statement without affecting its meaning (including the default label, which by convention is usually placed as the last label but does not have to be).

C and C++ programmers should note that the break statement is mandatory for every case in a switch statement (even the default case). This requirement is a good thing; it is common in C or C++ programs to forget the break statement, allowing execution to fall through to the next label and leading to bugs that are difficult to spot.
If you really want to, you can mimic C/C++ fall-through in C# by using a goto statement to go to the following case or default label. Using goto in general is not recommended, though, and this book does not show you how to do it!

In the following exercise, you will complete a program that reads the characters of a string and maps each character to its XML representation. For example, the left angle bracket character, <, has a special meaning in XML. (It’s used to form elements.) If you have data that contains this character, it must be translated into the text “&lt;” so that an XML processor knows that it is data and not part of an XML instruction. Similar rules apply to the right angle bracket (>), ampersand (&), single quotation mark (‘), and double quotation mark (”) characters. You will write a switch statement that tests the value of the character and traps the special XML characters as case labels.

## Write switch statements

1. Start Visual Studio 2010 if it is not already running.
2. Open the SwitchStatement project, located in the \Microsoft Press\Visual CSharp Step By Step\Chapter 4\SwitchStatement folder in your Documents folder.
3. On the Debug menu, click Start Without Debugging.

Visual Studio 2010 builds and runs the application. The application displays a form containing two text boxes separated by a Copy button.

![](img/463ad6792591f4a313df4fe3bda5f9d3_117_0.png)

4. Type the following sample text into the upper text box:

`inRange = (lo <= number) && (hi > number);`

5. Click Copy.

The statement is copied verbatim into the lower text box, and no translation of the <, &, or > character occurs.

6. Close the form, and return to Visual Studio 2010.

7. Display the code for MainWindow.xaml.cs in the Code and Text Editor window, and locate the copyOne method.

The copyOne method copies the character specified as its input parameter to the end of the text displayed in the lower text box. At the moment, copyOne contains a switch statement with a single default action. In the following few steps, you will modify this switch statement to convert characters that are significant in XML to their XML mapping. For example, the "<" character will be converted to the string "&lt;".

8. Add the following statements to the switch statement after the opening brace for the statement and directly before the default label:

```
case '<':
    target.Text += "&lt;";
    break;
```

If the current character being copied is a <, this code appends the string "&lt;" to the text being output in its place.

9. Add the following statements to the switch statement after the break statement you have just added and above the default label:

```
case '>':
    target.Text += "&gt;";
    break;
case '&':
    target.Text += "&amp;";
    break;
case '"':
    target.Text += "&quot;";
    break;
case '\'':
    target.Text += "&apos;";
    break;
```

> Note The single quotation mark (') and double quotation mark (") have a special meaning in C# as well as in XML—they are used to delimit character and string constants. The backslash (\) in the final two case labels is an escape character that causes the C# compiler to treat these characters as literals rather than delimiters.

10. On the Debug menu, click Start Without Debugging.

11. Type the following text into the upper text box:

```
inRange = (lo <= number) && (hi >= number);
```

12. Click Copy.

The statement is copied into the lower text box. This time, each character undergoes the XML mapping implemented in the switch statement. The target text box displays the following text:

```
inRange = (lo &lt;= number) &&amp;&amp; (hi &gt;= number);
```

13. Experiment with other strings, and verify that all special characters (<, >, &, " and ') are handled correctly.

14. Close the form.

In this chapter, you learned about Boolean expressions and variables. You saw how to use Boolean expressions with the if and switch statements to make decisions in your programs, and you combined Boolean expressions by using the Boolean operators.

- If you want to continue to the next chapter. Keep Visual Studio 2010 running, and turn to Chapter 5.
- If you want to exit Visual Studio 2010 now. On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

## Chapter 4 Quick Reference

| To | Do this | Example |
|---|---|---|
| Determine whether two values are equivalent | Use the == or != operator. | answer == 42 |
| Compare the value of two expressions | Use the <, <=, >, or >= operator. | age >= 21 |
| Declare a Boolean variable | Use the bool keyword as the type of the variable. | bool inRange; |
| Create a Boolean expression that is true only if two other conditions are true | Use the && operator. | inRange = (lo <= number) && (number <= hi); |
| Create a Boolean expression that is true if either of two other conditions are true | Use the || operator. | outOfRange = (number < to) || (hi < number); |
| Run a statement if a condition is true | Use an if statement. | if (inRange) process(); |
