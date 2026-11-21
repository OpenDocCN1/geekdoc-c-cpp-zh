| Java Statement | Equivalent Command in English |
| :--- | :--- |
| `speed = 0;` | Store a 0 in speed. |
| `a++;` | Increase the value of a by 1. |
| `inTheRed = cost > balance;` | If cost is greater than balance, set inTheRed to true. Otherwise set it to false. |

# Compound Statements

```
<compound-statement> ::= { <statement-list> }
<statement-list> ::= <statement> <statement-list> | <empty>
```

A compound statement consists of an opening brace, followed by any number of statements, followed by a closing brace. In the most common case, the statements inside the compound statement are expression statements. As you saw in the last section, expression statements all end with a semicolon. So you would get something that looks like this:

```
{
    expression;
    expression;
    ...
    expression;
}
```

But that is only one possibility. Each statement inside a compound statement may be any Java statement, and not all Java statements end with a semicolon.

A compound statement is a command to do the component statements in the order given. Here is the idea behind the compound statement: there are many places in the syntax of Java where only one statement is allowed. You will often find that you want to squeeze several statements into the place of one. No problem: that one statement can be a compound statement, which always lets you fit in as many statements as necessary. It is like being granted one wish and using that one to wish for more wishes.