In C#, you use the `if` statement to write a single-alternative decision structure. Here is the general format of the `if` statement:

```
if (expression)
{
    statement;
    statement;
    etc.
}
```

The statement begins with the word `if`, followed by an `expression` enclosed in a set of parentheses. Beginning on the next line is a set of statements enclosed in curly braces.

The `expression` that appears inside the parentheses is a Boolean expression. A **Boolean expression** is one that can be evaluated as either true or false. When the `if` statement executes, the Boolean expression is tested. If it is true, the statements that appear inside the curly braces are executed. If the Boolean expression is false, however, the statements inside the curly braces are skipped. We say that the statements inside the curly braces are **conditionally executed** because they are executed only if the Boolean expression is true.

If you are writing an `if` statement that has only one conditionally executed statement, you do not have to enclose the conditionally executed statement inside curly braces. Such an `if` statement can be written in the following general format:

```
if (expression)
    statement;
```

When an `if` statement written in this format executes, the Boolean expression is tested. If it is true, the one statement that appears on the next line is executed. If the Boolean expression is false, however, that one statement is skipped.

Although the curly braces are not required when there is only one conditionally executed statement, it is still a good idea to use them, as shown in the following general format:

```
if (expression)
{
    statement;
}
```

This is a good style for writing `if` statements because it minimizes errors. Remember, if you have more than one conditionally executed statement, those statements **must** be enclosed in curly braces. If you get into the habit of always enclosing the conditionally executed statements in a set of curly braces, it's less likely that you will forget them.

# Boolean Expressions and Relational Operators

Boolean expressions are named in honor of the English mathematician George Boole. In the 1800s, Boole invented a system of mathematics in which the abstract concepts of true and false can be used in computations.

Typically, the Boolean expression that is tested by an `if` statement is formed with a relational operator. A **relational operator** determines whether a specific relationship exists between two values. For example, the greater than operator (`>`) determines whether one value is greater than another. The equal to operator (`==`) determines whether two values are equal. Table 4.1 lists the relational operators that are available in C#.

The following is an example of an expression that uses the greater than (`>`) operator to compare two variables, `length` and `width`:

```
length > width
```