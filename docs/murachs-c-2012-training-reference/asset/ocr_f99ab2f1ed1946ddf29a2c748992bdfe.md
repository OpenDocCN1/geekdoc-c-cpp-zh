# # How to code conditional statements

Now that you know how to code Boolean expressions, you're ready to learn how to code conditional statements. These statements include the if-else statement and the switch statement.

# ## How to code if-else statements

Figure 5-3 shows how to use the if-else statement (or just if statement) to control the logic of your programs. This type of statement is the primary logical statement of all programming languages. It is the C# implementation of a control structure known as the selection structure because it lets you select different actions based on the results of Boolean expressions.

In the syntax summary in this figure, the brackets [ ] indicate that a clause is optional, and the ellipsis (...) indicates that the preceding element can be repeated as many times as needed. In other words, this syntax shows that you can code an if clause with or without else if clauses or an else clause. It also shows that you can code as many else if clauses as you need.

When an if statement is executed, C# begins by evaluating the Boolean expression in the if clause. If it's true, the statements within this clause are executed and the rest of the clauses in the if-else statement are skipped. If it's false, C# evaluates the first else if clause (if there is one). If its Boolean expression is true, the statements within this clause if clause are executed and the rest of the if-else statement is skipped. Otherwise, C# evaluates the next else if clause. This continues with any remaining else if clauses. Finally, if none of the clauses contains a Boolean expression that evaluates to true, C# executes the statements in the else clause. If the statement doesn't include an else clause, C# doesn't execute any statements.

When coding if-else statements, it's often a good coding practice to code a set of braces for each clause. However, if a clause only contains a single statement, you can omit the braces. Although omitting the braces saves you some typing and takes up less vertical space, coding the braces makes it easier to identify the statements for each clause, and it makes it easier for you to add more statements later.

In C#, whenever you use braces, you define a block of code. If you declare a variable within a block, that variable is available only to the other statements in the block. This can be referred to as block scope. As a result, if you need to access a variable outside of an if statement, you should declare it before the if statement.

When coding if statements, it's a common practice to code one if statement within another if statement. This is known as nested if statements. When you code nested if statements, it's a good practice to indent the nested statements and their clauses. This clearly identifies where the nested statement begins and ends. In the last example in this figure, you can see that C# will execute the nested if statement only if the customer type is R. Otherwise, it executes the statements in the outer else clause.