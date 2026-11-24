![](bbox=[0.19, 0.06, 0.7, 0.28])

FIGURE 5.3 If-Then-Else Flow of Control

# The If-Then-Else Form

In C++, the if statement comes in two forms: the _If-Then-Else_ form and the _If-Then_ form. Let's look first at the If-Then-Else. Here is its syntax template:

```
if Statement (the If-Then-Else form)

if ( Expression )
   Statement1A
else
   Statement1B
```

The expression in parentheses can be of any simple data type. Almost without exception, it will be a logical (Boolean) expression; if not, its value is implicitly coerced to type **bool**. At run time, the computer evaluates the expression. If the value is **true**, the computer executes Statement1A. If the value of the expression is **false**, it executes Statement1B. Statement1A is often called the _then-clause_; Statement1B, the _else-clause_. FIGURE 5.3 illustrates the flow of control of the If-Then-Else. In the figure, Statement2 is the next statement in the program after the entire if statement.

Notice that a C++ if statement uses the reserved words **if** and **else** but does not include the word _then_. We use the term _If-Then-Else_ because it corresponds to how we say things in English: "If something is true, _then_ do this, _else_ do that."

The following code fragment shows how to write an if statement in a program. Observe the indentation of the then-clause and the else-clause, which makes the statement easier to read. Also notice the placement of the statement following the if statement.

```
if (hours <= 40.0)
   pay = rate * hours;
else
   pay = rate * (40.0 + (hours - 40.0) * 1.5);
cout << pay;
```

In terms of instructions to the computer, this code fragment says, "If **hours** is less than or equal to 40.0, compute the regular pay and then go on to execute the output statement. But if **hours** is greater than 40, compute the regular pay and the overtime pay, and then go on to execute the output statement." FIGURE 5.4 shows the flow of control of this if statement.