# COMPILER ERRORS, DEBUGGERS, AND CONFIGURATIONS

There are a few loose ends that we should tie up before we move on: compiler errors, debugging, and build configurations. These are more about how programmers construct C# programs than the language itself.

# Compiler Errors and Warnings

As you write C# programs, you will sometimes accidentally write code that the compiler cannot figure out. The compiler will not be able to transform your code into something the computer can understand.

When this happens, you will see two things. When you try to run your program, you will see the Error List window appear, listing problems that the compiler sees. Double-clicking on an error takes you to the problematic line. You will also see broken code underlined with a red squiggly line. You may even see this appear as you type.

Sometimes, the problem and its solution are apparent. Other times, it may not be so obvious. Bonus Level B provides suggestions for what to do when you cannot get your program to compile. As with all of the bonus levels, feel free to jump over and do it whenever you have an interest or need. You do not need to wait until you have completed all the levels before it.

If you're watching your code closely, you might have already seen the compiler error's less-scary cousin: the compiler warning. A compiler warning means the compiler can make the code work, but it thinks it is suspicious. For example, when we do something like `string name = Console.ReadLine();`, you may have noticed that you get a warning that states, "Converting null literal or possible null value to a non-nullable type." That code even has a green squiggly mark under it to highlight the potential problem.

This particular warning is trying to tell you that `ReadLine` may not give you *any* response back (a lack of value called `null`, which is distinct from text containing no characters). We'll learn how to deal with these missing values in Level 22. For now, you can ignore this particular compiler warning; we won't be doing anything that would cause it to happen.

# Debugging

Writing code that the compiler can understand is only the first step. It also needs to do what you expected it to do. Trying to figure out why a program does not do what you expected and then adjusting it is called *debugging*. It is a skill that takes practice, but Bonus Level C will show you the tools you can use in Visual Studio to make this task less intimidating. Like the other bonus levels, jump over and read this whenever you have an interest or a need.

# Build Configurations

The compiler uses your source code and configuration data to produce software the computer can run. In the C# world, configuration data is organized into different build configurations. Each configuration provides different information to the compiler about how to build things. There are two configurations defined by default, and you rarely need more. Those configurations are the Debug configuration and the Release configuration. The two are mostly the same. The main difference is that the Release configuration has optimizations turned on,