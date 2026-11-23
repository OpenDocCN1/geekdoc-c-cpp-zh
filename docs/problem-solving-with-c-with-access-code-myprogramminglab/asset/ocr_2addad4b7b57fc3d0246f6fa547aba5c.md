Notice that the constant is followed by a colon. Also note that you cannot have two occurrences of `case` with the same constant value after them, since that would be an ambiguous instruction.

A **break** statement consists of the keyword `break` followed by a semicolon. When the computer executes the statements after a `case` label, it continues until it reaches a `break` statement. When the computer encounters a `break` statement, the `switch` statement ends. If you omit the `break` statements, then after executing the code for one `case`, the computer will go on to execute the code for the next `case`.

Notice that you can have two `case` labels for the same section of code. In the `switch` statement in Display 3.6, the same action is taken for the values 'D' and 'F'. This technique can also be used to allow for both upper- and lowercase letters. For example, to allow both lowercase 'a' and uppercase 'A' in the program in Display 3.6, you can replace

```
case 'A':
    cout << "Excellent. "
         << "You need not take the final.\n";
    break;
```

with the following:

```
case 'A':
case 'a':
    cout << "Excellent. "
         << "You need not take the final.\n";
    break;
```

Of course, the same can be done for all the other letters.

If no `case` label has a constant that matches the value of the controlling expression, then the statements following the `default` label are executed. You need not have a `default` section. If there is no `default` section and no match is found for the value of the controlling expression, then nothing happens when the `switch` statement is executed. However, it is safest to always have a `default` section. If you think your `case` labels list all possible outcomes, then you can put an error message in the `default` section. This is what we did in Display 3.6.

# switch Statement

# SYNTAX

```
switch (Controlling_Expression)
{
    case Constant_1:
        Statement_Sequence_1
        break;
```

(continued)