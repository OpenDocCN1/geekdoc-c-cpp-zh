
- 4. Type the following sample text into the upper text box:

```
inRange = (lo <= number) && (hi >= number);
```

- 5. Click Copy:

The statement is copied verbatim into the lower text box, and no translation of the <, &, or > character occurs.

- 6. Close the form, and return to Visual Studio 2010.

- 7. Display the code for MainWindow.xaml.cs in the Code and Text Editor window, and locate the copyOne method.

The copyOne method copies the character specified as its input parameter to the end of the text displayed in the lower text box. At the moment, copyOne contains a switch statement with a single default action. In the following few steps, you will modify this switch statement to convert characters that are significant in XML to their XML mapping. For example, the "<" character will be converted to the string "&lt;";.

- 8. Add the following statements to the switch statement after the opening brace for the statement and directly before the default label:

case '<':
    target.Text += "&lt;";
    break;

If the current character being copied is a <, this code appends the string "&lt;" to the text being output in its place.

- 9. Add the following statements to the switch statement after the break statement you have just added and above the default label:

case '>':
    target.Text += "&gt;";
    break;
case '&':
    target.Text += "&amp;";
case '"':
    target.Text += "&quot;";
    break;
case '\'':
    target.Text += "&#39;";
    break;

> **Note** The single quotation mark (') and double quotation mark (") have a special meaning in C# as well as in XML—they are used to delimit character and string constants. The backslash (\) in the final two case labels is an escape character that causes the C# compiler to treat these characters as literals rather than delimiters.

- 10. On the Debug menu, click Start Without Debugging.

- 11. Type the following text into the upper text box:

```
inRange = (lo <= number) && (hi >= number);
```

- 12. Click Copy.

The statement is copied into the lower text box. This time, each character undergoes the XML mapping implemented in the switch statement. The target text box displays the following text:

```
inRange = (lo &lt;= number) &amp;&amp; (hi &gt;= number);
```

- 13. Experiment with other strings, and verify that all special characters (<, >, &, " and ') are handled correctly.

- 14. Close the form.

In this chapter, you learned about Boolean expressions and variables. You saw how to use Boolean expressions with the if and switch statements to make decisions in your programs, and you combined Boolean expressions by using the Boolean operators.

- If you want to continue to the next chapter Keep Visual Studio 2010 running, and turn to Chapter 5.
- If you want to exit Visual Studio 2010 now On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

## Chapter 4 Quick Reference

| To | Do this | Example |
|---|---|---|
| Determine whether two values are equivalent | Use the == or != operator. | answer == 42 |
| Compare the value of two expressions | Use the <, <=, >, or >= operator. | age >= 21 |
| Declare a Boolean variable | Use the bool keyword as the type of the variable. | bool inRange; |
| Create a Boolean expression that is true only if two other conditions are true | Use the && operator. | inRange = (lo <= number) && (number <= hi); |
| Create a Boolean expression that is true if either of two other conditions are true | Use the || operator. | outOfRange = (number < to) || (hi < number); |
| Run a statement if a condition is true | Use an if statement. | if (inRange) process(); |
| Run more than one statement if a condition is true | Use an if statement and a block. | `if (seconds == 59)<br>{<br>    seconds = 0;<br>    minutes++;<br>}` |
| Associate different statements with different values of a controlling expression | Use a switch statement. | `switch (current)<br>{<br>    case 0:<br>    ...<br>    break;<br>    case 1:<br>    ...<br>    break;<br>    default :<br>    ...<br>    break;<br>}` |

## Chapter 5

### Using Compound Assignment and Iteration Statements

After completing this chapter, you will be able to:

- Update the value of a variable by using compound assignment operators.
- Write while, for, and do iteration statements.
- Step through a do statement and watch as the values of variables change.

In Chapter 4, "Using Decision Statements," you learned how to use the if and switch constructs to run statements selectively. In this chapter, you'll see how to use a variety of iteration (or looping) statements to run one or more statements repeatedly. When you write iteration statements, you usually need to control the number of iterations that you perform. You can achieve this by using a variable, updating its value with each iteration, and stopping the process when the variable reaches a particular value. You'll also learn about the special assignment operators that you should use to update the value of a variable in these circumstances.

### Using Compound Assignment Operators

You've already seen how to use arithmetic operators to create new values. For example, the following statement uses the plus operator (+) to display to the console a value that is 42 greater than the variable answer:

```
Console.WriteLine(answer + 42);
```

You've also seen how to use assignment statements to change the value of a variable. The following statement uses the assignment operator to change the value of answer to 42:

```
answer = 42;
```

If you want to add 42 to the value of a variable, you can combine the assignment operator and the addition operator. For example, the following statement adds 42 to answer. After this statement runs, the value of answer is 42 more than it was before:

```
answer = answer + 42;
```

Although this statement works, you'll probably never see an experienced programmer write code like this. Adding a value to a variable is so common that C# lets you perform this task in shorthand manner by using the operator +=. To add 42 to answer, you can write the following statement:

```
answer += 42;
```

You can use this shortcut to combine any arithmetic operator with the assignment operator, as the following table shows. These operators are collectively known as the compound assignment operators.

| Don't write this | Write this |
|---|---|
| variable = variable * number; | variable *= number; |
| variable = variable / number; | variable /= number; |
| variable = variable % number; | variable %= number; |
| variable = variable + number; | variable += number; |
| variable = variable - number; | variable -= number; |

> Tip The compound assignment operators share the same precedence and right associativity as the simple assignment operators.

The += operator also works on strings; it appends one string to the end of another. For example, the following code displays “Hello John” on the console:

```
string name = "John";
string greeting = "Hello ";
greeting += name;
Console.WriteLine(greeting);
```

You cannot use any of the other compound assignment operators on strings.

> Note Use the increment (++) and decrement (--) operators instead of a compound assignment operator when incrementing or decrementing a variable by 1. For example, replace
> count += 1;
> with
> count++;

### Writing while Statements

You use a while statement to run a statement repeatedly while some condition is true. The syntax of a while statement is as follows:

```
while ( booleanExpression )
    statement
```

The Boolean expression is evaluated, and if it is true, the statement runs and then the Boolean expression is evaluated again. If the expression is still true, the statement is repeated and then the Boolean expression is evaluated again. This process continues until the Boolean expression evaluates to false, when the while statement exits. Execution then continues with the first statement after the while statement. A while statement shares many syntactic similarities with an if statement (in fact, the syntax is identical except for the keyword):

- The expression must be a Boolean expression.
- The Boolean expression must be written inside parentheses.
- If the Boolean expression evaluates to false when first evaluated, the statement does not run.
- If you want to perform two or more statements under the control of a while statement, you must use braces to group those statements in a block.

Here's a while statement that writes the values 0 through 9 to the console:

```
int i = 0;
while (i < 10)
{
    Console.WriteLine(i);
    i++;
}
```

All while statements should terminate at some point. A common beginner's mistake is forgetting to include a statement to cause the Boolean expression eventually to evaluate to false and terminate the loop, which results in a program that runs forever. In the example, the i++ statement performs this role.

> Note The variable i in the while loop controls the number of iterations that it performs. This is a common idiom, and the variable that performs this role is sometimes called the Sentinel variable.

In the following exercise, you will write a while loop to iterate through the contents of a text file one line at a time and write each line to a text box in a form.

### Write a while statement

- 1. Using Microsoft Visual Studio 2010, open the WhileStatement project, located in the \\Microsoft Press\\Visual CSharp Step By Step(Chapter 5)\\WhileStatement folder in your Documents folder.
- 2. On the Debug menu, click Start Without Debugging.

Visual Studio 2010 builds and runs the application. The application is a simple text file viewer that you can use to select a text file and display its contents.
