
## BREAKPOINTS

The first step in using the debugger is getting it to suspend your program as it is running. Pausing will happen in any of the following situations:

- 1. Hitting pause while running. The pause button replaces the green play arrow after launching. The debugger pauses your program when you press this, but the computer runs instructions so fast that this is not a very precise tool.
- 2. When an exception is encountered. When an unhandled exception (Level 35) is encountered, the debugger will suspend your program rather than terminate it, allowing you to inspect your program's state while it is in its death throes.
- 3. At a breakpoint. A breakpoint allows you to mark a line or expression as a stopping point. When your program reaches the marked code, it will suspend the program.

Breakpoints are the most versatile way to inspect your program as it runs, and they are a crucial tool to master. In Visual Studio, you can add breakpoints in several ways:

- Right-click on a line of code and choose Breakpoint > Insert Breakpoint.
- With the cursor on the interesting code, press F9.
- Click on the area left of the line numbers where breakpoints show up.

When a breakpoint is added, you will see a red dot in the bar left of the line numbers. The code with the breakpoint will also be marked with a maroon color.

![](img/9ce8c0e963fe8294e46e67b61b01d03b_468_0.png)

Removing a breakpoint is as easy as clicking on the red breakpoint dot or pressing F9.

Your running program will pause when it reaches a line with a breakpoint on it. Once suspended, Visual Studio shows you many tools to inspect your running program.

![](img/9ce8c0e963fe8294e46e67b61b01d03b_468_1.png)

Your view may vary somewhat. If you are missing one of these windows, you can open them from the menu under Debug > Windows.

Most of these windows are self-explanatory, but let's look at some of the more useful ones.

- 1. Call Stack. This window shows the current state of the call stack. The image above shows it on the right half. The current method is at the top of the stack. The method that called it appears under it. The picture shows only two methods on the call stack, but most situations will have far more. You can double-click on any of the call stack frames to focus on that method in the stack, changing the details of many of the other windows.
- 2. Locals. This window shows the current value of all local variables and parameters. It can also usually let you type in new values for any variable.
- 3. Watch. This window allows you to type in expressions that you want to track the value of. It is most useful when you want to keep an eye on the value of an expression that isn't already in a variable. For example, you could enter min > max as a watch. You wouldn't expect this to be false, but doing this reveals our first problem: it is true at this breakpoint!
- 4. Immediate Window. This window lets you type in code that is evaluated immediately, showing the result. You can use variables and methods from your code here as well.

On top of that, the code editor gains special abilities while debugging. If you hover over a variable or an expression, it will show you its current value.

With a breakpoint on the first line of Clamp, we can see that if we type in -1, value is 0, min is 10, and max is -1. These variables are scrambled! The debugger does not fix bugs for you; it just provides you with the information needed to find the bug. Knowing we're passing our arguments in the wrong order, the fix is easy. We simply put the arguments in the proper order:

```
Console.WriteLine("Enter a number: ");
double number = Convert.ToDouble(Console.ReadLine());
double clampedNumber = Clamp(number, 0, 10);
Console.WriteLine($"Clamped: {clampedNumber}");
```

With this change, entering -1 gives us the correct value of 0. When we try 5, it does not give us the expected 5, nor does 20 produce the expected 10. We have a second bug.

## STEPPING THROUGH CODE

Once the debugger has suspended your program, you can step through your code one line at a time to see how it changes. The buttons for this in Visual Studio are on the main toolbar:

![](img/9ce8c0e963fe8294e46e67b61b01d03b_469_0.png)

From left to right, these buttons are Step Into, Step Over, and Step Out.

Each allows you to move forward a little bit in your program in different ways. Step Into and Step Over are the same most of the time, advancing a single line in your code. The difference between them comes on a line with a method call. Step Into goes into the called method, while Step Over just goes to the following line in the current method. Step Out advances until the current method completes.

If you right-click on a line, you can also choose Run to Cursor, which will execute statements until the line is reached, letting you fast-forward to a specific spot.

There is also as scary option in that same context menu: Set Next Statement. This command sets the chosen line as the next one to run. It does not run the intervening code. It is powerful, letting you jump to other places in the method at your whim. But it is dangerous because it can run your code in unnatural ways, which can break things.

When you are ready to resume running, press the green Continue button at the top of Visual Studio. This will resume running like normal until the next breakpoint is reached.

Stepping through code can help us determine why our code is returning the wrong value. We can put a breakpoint at the start of Clamp and then step through it to see which code path is running. As expected, it does the first if check and continues to the following line. But on the line if (value < max), it goes to the return statement, contrary to what we would expect. When we see this, we can determine that the if statement's condition is wrong—it should be > max, not < max. After this second fix, the program is now working correctly.

## Edit and Continue and Hot Reload

Visual Studio has two closely related features that make debugging even better: Edit and Continue and Hot Reload. These two features both allow you to make changes to your code while it is running and have the changes applied immediately without needing to recompile and restart your program.

If you are stopped at a breakpoint, you can edit the running method. By saving the file, the new, updated version will be recompiled and used going forward. This is the Edit and Continue feature.

Even if you're not stopped at a breakpoint, you can make changes to your code and ask Visual Studio to take your changes and apply them to the running program. This is the Hot Reload feature, and you can activate it with the red flame icon:

![](img/9ce8c0e963fe8294e46e67b61b01d03b_470_0.png)

Hot Reload doesn't require you to be stopped at a breakpoint, but it does not swap out any currently running method. (You won't see the changes until the method gets called again.)

By default, you must push the Hot Reload button to trigger it, but if you click on the dropdown arrow next to it, you will see an option to enable Hot Reload on File Save, which prevents you from needing to push the button every time.

Between these two features, most situations allow you to edit code while it is running. The only case that isn't covered is editing the currently running method without pausing it first. Perhaps this limitation will be removed someday.

These two features are not able to apply every imaginable edit. Certain aggressive edits, referred to as "rude" edits, won't work. The list of rude edits shrinks with each update, and it is hard to describe every scenario anyway. Rather than memorizing some obscure rules, just attempt the desired edit. If it can be applied, great! If not, just recompile and restart.

## BREAKPOINT CONDITIONS AND ACTIONS

Breakpoints can be more nuanced than just "always stop when you reach here." Breakpoint conditions let you use an expression that must be true to engage the breakpoint. Conditions are helpful for frequently hit breakpoints, but you only want to stop under specific scenarios. Breakpoint actions let you display text instead of (or in addition to) suspending the program. The text can include expressions to evaluate inside curly braces, like interpolated strings.

Both breakpoint conditions and actions can be configured by right-clicking on the red circle in the left gutter and choosing the corresponding item.

| | Knowledge Check | Debugging | 25 XP |
|---|---|---|---|
| | Check your knowledge with the following questions: | | |
| 1. | True/False. You can attach a debugger to a program built in the Release configuration. | | |
| 2. | True/False. The debugger will suspend your program if an unhandled exception occurs. | | |
| 3. | True/False. In some cases, you can edit your source code while execution is paused and resume with the changes. | | |
| | Answers: (1) True. (2) True. (3) True. | | |
