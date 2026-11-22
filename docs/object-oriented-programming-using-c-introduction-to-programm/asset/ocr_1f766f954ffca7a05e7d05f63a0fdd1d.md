opening curly braces. This traditional format makes the variables easier to locate when reading the function later. The code following this paragraph shows the beginning of a typical C++ program that will use variables of several types.

```
int main()
{
    int myAge,
    int yourAge;
    char myMiddleInitial;
    double myMoney, yourMoney;
    // More statements usually would belong here
    return 0;
}
```

> 30 The line that starts with two forward slashes (//) in this example is a comment. You will learn about comments in the next section.

> 33 In the C programming language, which was a predecessor to C++, all variables had to be declared within a function before any executable statements could be included. Although C++ does not require this rigid format, many programmers still think it is good form to declare all variables at the beginning of every function.

Notice that the integer variables myAge and yourAge are each declared in a separate statement. On the other hand, the two double variables, myMoney and yourMoney, are declared in the same statement. When you declare two variables within the same statement, you separate the variable names with a comma and place the semicolon at the end of the list of all the variables of that type. Either style of variable declaration (separate statements or a shared statement) is acceptable when you declare multiple variables of the same type.

As a matter of style, some programmers prefer always to declare each variable in its own statement. This makes it easier to remove a single variable if it is no longer needed. Others prefer a style in which variables of the same type are declared in the same statement but each is listed in a separate line, as in the following example:

```
int myAge,
    yourAge,
    hisAge;
```

These three variables are declared in a single statement – notice no semicolon appears until the end of the last line. By using separate lines, it is easier to see each variable, and by indenting the second and third lines, it is easier to see they are continuations of the statement started in the first line.

Explicitly stating the value of a variable is called assignment and is achieved with the assignment operator =. You can assign a value to a variable in the same statement that declares the variable, or assign the value later in another statement. For instance, in Figure 1-8, the variable midTermScore is declared in one statement and assigned a value in a separate statement. The variable finalScore is declared and assigned a value at the same time. Assigning a value to a variable upon creation is often referred to as initializing the variable.