**20 NOTE** When you create a block using curly braces, you do not have to place multiple statements within it. It is perfectly legal to block a single statement. Blocking a single statement can be a useful technique to help prevent future errors. When a program later is modified to include multiple statements that depend on the `if`, it is easy to forget to add curly braces. You will naturally place the additional statements within the block if the braces are already in place.

**22 NOTE** It is also legal to create a block that contains no statements. You usually do so only when starting to write a program, as a reminder to yourself to add statements later.

You can place any number of statements within the block contained by the curly braces, including another `if` statement. Of course, if the second `if` statement is the only statement that depends on the `if`, then no braces are required. Figure 3-7 shows the logic of a **nested `if`** statement—one in which one decision structure is contained within another. With a nested `if` statement, a second `if`’s Boolean expression is tested only when the first `if`’s Boolean expression evaluates as `true`.

![](bbox=[0.21, 0.45, 0.7, 0.7])

```
if (number > LOW)
    if (number < HIGH)
        Console.WriteLine("{0} is between {1} and {2}",
        number, LOW, HIGH);
```

Figure 3-7 Flowchart and code showing the logic of a nested if

Figure 3-8 shows a program that contains the logic. When a user enters a number greater than 5 in the program in Figure 3-8, the first if expression evaluates as true and the if