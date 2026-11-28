![](bbox=[0.12, 0.085, 0.17, 0.16])

# The while Loop

The while loop has two important parts: (1) an expression that is tested for a true or false value and (2) a statement or block that is repeated as long as the expression is true. Figure 5-1 shows the general format of the while loop and a flowchart visually depicting how it works.

# Figure 5-1

```
while (condition)
{
    statement;
    statement;
    // Place as many statements
    // here as necessary
}
```

![](bbox=[0.58, 0.23, 0.76, 0.44])

Let's look at each part of the while loop. The first line, sometimes called the loop header, consists of the key word while followed by a condition to be tested enclosed in parentheses. The condition is expressed by any expression that can be evaluated as true or false. Next comes the body of the loop. This contains one or more C++ statements.

Here's how the loop works. The condition expression is tested, and if it is true, each statement in the body of the loop is executed. Then, the condition is tested again. If it is still true, each statement is executed again. This cycle repeats until the condition is false.

Notice that, as with an if statement, each statement in the body to be conditionally executed ends with a semicolon, but there is no semicolon after the condition expression in parentheses. This is because the while loop is not complete without the statements that follow it. Also, as with an if statement, when the body of the loop contains two or more statements, these statements must be surrounded by braces. When the body of the loop contains only one statement, the braces may be omitted. Essentially, the while loop works like an if statement that can execute over and over. As long as the expression in the parentheses is true, the conditionally executed statements will repeat.

Program 5-1 uses a while loop to print “Hello” five times.

# Program 5-1

```
1 // This program demonstrates a simple while loop.
2 #include <iostream>
3 using namespace std;
4

```

(program continues)