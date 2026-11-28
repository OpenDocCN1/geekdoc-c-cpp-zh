# 338 Chapter 48 Debugging Your Code

If you're debugging, the debugger will halt on that line of code and point out the problem to you. As I said earlier, in some cases, you can make edits to your code and continue. Perhaps you want to fix this by checking to ensure that `random` is not `null` before calling the `Next` method like this:

```
public int RollDie(Random random)
{
    if(random == null)
    {
        return random.Next(6);
    }
    throw new ArgumentNullException(nameof(random));
}
```

But after you've made these edits, if you try to continue executing, you'll still be on that line (now inside of the `if` statement). You could just restart the program, or you could use the Set Next Statement tool by selecting the `if(random == null)` line, then right-click and choose **Set Next Statement**, and then press the Continue button on the Debug toolbar. This will start your program running at the chosen line. Your program will check for `null` like you want, and you'll be able to move forward without needing to restart.

It's an extremely powerful tool, but there's a dark side to it as well. It is incredibly easy to misuse it and put your program in a weird state that it can't get into naturally. Take the code below, for instance:

```
static void Main(string[] args)
{
    int b = 2;
    if (b > 2)
    {
        Console.WriteLine("How can this be?");
    }
    b *= 2;
}
```

In the normal course of execution, we'd never be able to get inside of that `if` block. But, if you run this code and set a breakpoint at the closing curly brace of the method, then use Set Next Statement to move back up to the `if` statement, `b` will be 4, and the code inside of the `if` block will get executed.

It is very easy to accidentally get your program into an inconsistent state like this when you use the Set Next Statement tool, so it is important to keep this in mind as you use the feature. Even if you think you've fixed a problem, you'll still want to rerun the program from scratch again, just to be sure everything is working like it should.

# Try It!

Debugging Quiz. Answer the following questions to check your understanding. When you're done, check your answers against the ones below. If you missed something, go back and review the section that talks about it.

+   1. True/False. You can easily debug a program that was compiled in release mode.
+   2. True/False. Debug mode creates executables that are larger and slower than release mode.
+   3. True/False. If an exception occurs in debug mode, your program will be suspended, allowing you to debug it, even if you haven't set a breakpoint.
+   4. True/False. In release mode, Visual Studio will stop at breakpoints.
+   5. True/False. In some cases, you can edit your source code while execution is paused and continue with the changes.

Answers: (1) False. (2) True. (3) True. (4) False. (5) True.