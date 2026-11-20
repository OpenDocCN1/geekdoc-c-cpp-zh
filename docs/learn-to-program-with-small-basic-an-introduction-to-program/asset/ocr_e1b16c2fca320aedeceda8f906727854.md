Need to find the problem fast? Just double-click the error message to jump to the line that contains the error. (Pretty awesome, huh?)

# Logic Errors

Sometimes, you might make a mistake in your program's logic. These *logic errors* cause your programs to produce the wrong results. For example, if you accidentally used a minus sign instead of a plus sign, you've made a logic error. Your program runs normally, but the output's incorrect!

Logic errors are called *bugs*, and *debugging* is the process we use for finding and fixing these bugs. For short programs, you might be able to locate the bugs by *hand tracing*, which means you read the program line by line and write down the output you expect for each step. Another common technique is to insert additional `WriteLine()` statements to print the output at different parts of the program. This helps you narrow down the lines where the program might have gone wrong.

# Runtime Errors

*Runtime errors* happen after you run your program, when it experiences a problem that's not solved in your code. For example, your user may enter bad numbers that can cause your program to stop working, or crash. You'll discover these errors yourself when you start tinkering with Small Basic.

# Programming Challenges

+   1. Write a program that displays your name and age, similar to the following output. Use colors to make the output fit your own style!

```
My name is Sandra Wilson
I am 12 years old
```

+   2. Replace the question marks in the following program with strings that give your user information about a US president of your choice. Run the program to check its output.

```
TextWindow.Write("?" + " was the " + "?")
TextWindow.WriteLine("president of the United States.")
```

+   3. Cathy wrote the following program to figure out how much money she earned from babysitting. But there's a problem: her program doesn't work. Help Cathy find the bug in her program and fix it.

```
' This program computes my earnings from babysitting.
' Hours worked: 20
' Pay rate: $4 per hour
TextWindow.WriteLine("I earned: $" (20 * 4))
```