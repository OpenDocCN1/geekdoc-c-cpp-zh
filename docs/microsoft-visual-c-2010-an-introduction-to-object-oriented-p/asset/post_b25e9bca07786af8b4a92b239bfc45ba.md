
![](img/f1b4a785ba4bd1b5fcca58e87f49466a_168_0.png)

Figure 4-2 Flowchart including a decision

Figure 4-2 shows a **decision structure**—one that involves choosing between alternative courses of action based on some value within a program. When reduced to their most basic form, all computer decisions are true-or-false decisions. This is because computer circuitry consists of millions of tiny switches that are either “on” or “off,” and the result of every decision sets one of these switches in memory. The values true and false are Boolean values; every computer decision

## Understanding Logic-Planning Tools and Decision Making

- 1. A sequence structure has three or more alternative logical paths.
- 2. A decision structure involves choosing between alternative courses of action based on some value within a program.
- 3. When reduced to their most basic form, all computer decisions are yes-or-no decisions.

The false statement is #1. In a sequence structure, one step follows another unconditionally.

## Making Decisions Using the if Statement

You learned about Boolean expressions and the bool data type in Chapter 2. Table 2-4 summarizes how you use the comparison operators.

In the chapter Introduction to Methods, you will learn to write methods that return values. A method call that returns a Boolean value also can be used as the tested expression in an if statement.

The if and if-else statements are the two most commonly used decision-making statements in C#. You use an if statement to make a single-alternative decision. In other words, you use an if statement to determine whether an action will occur. The if statement takes the following form:

```
if(testedExpression)
statement;
```

where testedExpression represents any C# expression that can be evaluated as true or false and statement represents the action that will take place if the expression evaluates as true. You must place the if statement's evaluated expression between parentheses.

Usable expressions in an if statement include Boolean expressions such as amount > 5 and month == "May" as well as the value of bool variables such as isValidIDNumber. If the expression evaluates as true, then the statement executes. Whether the expression evaluates as true or false, the program continues with the next statement following the complete if statement.

In some programming languages, such as C++, nonzero numbers evaluate as true and 0 evaluates as false. However, in C#, only Boolean expressions evaluate as true and false.

For example, the code segment written and diagrammed in Figure 4-3 displays “A” and “B” when number holds a value less than 5. The expression number < 5 evaluates as true, so the statement that displays “A” executes. Then the independent statement that displays “B” executes.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_170_0.png)

Figure 4-3 Flowchart and code including a typical if statement followed by a separate statement

You can leave a space between the keyword if and the opening parenthesis if you think that format is easier to read.

When an evaluated expression is false, the rest of the statement does not execute. For example, when number is 5 or greater in Figure 4-3, only “B” is displayed. Because the expression number < 5 is false, the statement that displays “A” never executes.

In Figure 4-3, notice there is no semicolon at the end of the line that contains if(number < 5). The statement does not end at that point; it ends after Console.WriteLine("A");. If you incorrectly insert a semicolon at the end of if(number < 5), then the statement says, “If number is less than 5, do nothing; then, no matter what the value

of number is, the next independent statement displays "A". Figure 4-4 shows the flowchart logic that matches the code when a semicolon is placed at the end of the if expression.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_171_0.png)

Figure 4-4 Flowchart and code including an if statement with a semicolon following the if expression

Although it is customary, and good style, to indent any statement that executes when an if Boolean expression evaluates as true, the C# compiler does not pay any attention to the indentation. Each of the following if statements displays "A" when number is less than 5. The first shows an if written on a single line; the second shows an if on two lines but with no indentation. The third uses conventional indentation.

> Although these first two formats work for if statements, they are not conventional and using them makes a program harder to understand.

```
if(number < 5) Console.WriteLine("A");
if(number < 5)
Console.WriteLine("A");
if(number < 5)
    Console.WriteLine("A");
```

When you want to execute two or more statements conditionally, you must place the statements within a block. A block is a collection of one or more statements contained within a pair of curly braces. For example, the code segment written and diagrammed in Figure 4-5 displays both "C" and "D" when number is less than 5, and it displays neither when number is not less than 5.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_172_0.png)

```
if(number < 5)
{
   Console.WriteLine("C");
   Console.WriteLine("D");
}
```

> Notice the curly braces that create a block.

Figure 4-5 Flowchart and code including a typical if statement containing a block

Indenting alone does not cause multiple statements to depend on the evaluation of a Boolean expression in an if. For multiple statements to depend on an if, they must be blocked with braces. For example, Figure 4-6 shows two statements that are indented below an if expression. When you glance at the code, it might first appear that both statements depend on the if; in fact, however, only the first one does, as shown in the flowchart, because the statements are not blocked.

> The if expression that precedes the block is the control statement for the decision structure.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_172_1.png)

```
if(number < 5)
   Console.WriteLine("C");
   Console.WriteLine("D");
```

> Notice that without the curly braces, only the first WriteLine() statement is dependent on the decision. The second WriteLine() statement is a stand-alone statement that always executes even though it is indented. It is poor programming practice to indent a statement below an if expression if it does not depend on the if expression.

Figure 4-6 Flowchart and code including an if statement that is missing curly braces or that has inappropriate indenting

In C#, it is customary to align opening and closing braces in a block. Some programmers prefer to place the opening brace on the same line as the if expression instead of giving the brace its own line. This style is called the K & R style, named for Brian Kernighan and Dennis Ritchie, who wrote the first book on the C programming language.

When you create a block using curly braces, you do not have to place multiple statements within it. It is perfectly legal to block a single statement. Blocking a single statement can be a useful technique to help prevent future errors. When a program later is modified to include multiple statements that depend on the if, it is easy to forget to add curly braces. You will naturally place the additional statements within the block if the braces are already in place. It also is legal to create a block that contains no statements. You usually do so only when starting to write a program, as a reminder to yourself to add statements later.

You can place any number of statements within the block contained by the curly braces, including other if statements. Of course, if a second if statement is the only statement that depends on the first if, then no braces are required. Figure 4-7 shows the logic for a nested if statement—one in which one decision structure is contained within another. With a nested if statement, a second if’s Boolean expression is tested only when the first if’s Boolean expression evaluates as true.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_173_0.png)

```
if(number > LOW)
if(number < HIGH)
Console.WriteLine("{0} is between {1} and {2}",
number, LOW, HIGH);
```

Figure 4-7 Flowchart and code showing the logic of a nested if

Figure 4-8 shows a program that contains the logic. When a user enters a number greater than 5 in the program in Figure 4-8, the first if expression evaluates as true and the if statement that tests whether the number is less than 10 executes. When the second if evaluates as true, the Console.WriteLine() statement executes. However, if the second if is false, no output occurs. When the
