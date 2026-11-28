```
{
    // ...
}
#endregion
```

The compiler ignores regions, but Visual Studio and other IDEs include regions in the editor feature called code folding. You can see small boxes with + and - symbols to the left of the code. Clicking on these will hide that section of code. Most IDEs will give you foldable sections for methods, types, and even things like try/catch blocks and loops. Regions marked with #region and #endregion will also be foldable.

Some programmers use regions to organize parts of their code. They might have a #region Fields and a #region Constructors. Regions can be handy if done right, though my personal experience shows that this is hard to do. One of three things usually happens. In some instances, the type is small enough that #region Everything adds more clutter than value. Other times, people accidentally (or lazily) put things in the wrong region, making them misplaced. In other cases, regions mark parts of a class that you really ought to extract into its own class and object. There are plenty of C# programmers who dislike (even hate) regions. Use them as you see fit, but make sure they serve their purpose well.

You can nest regions, but every #region must have a matching #endregion.

# Working with Conditional Compilation Symbols

The compiler can use conditional compilation symbols (or symbols) to decide what parts of a code file to include. These symbols are either present or not, though a C# programmer would say that the symbol is defined or not. The Debug configuration defines the DEBUG symbol, while the Release configuration does not. (These symbols are usually written in ALL_CAPS.) Using these symbols, we can tell the compiler to include a section of code or not based on whether a symbol is defined by using #if [SYMBOL] and #endif. For example:

```
Console.WriteLine("Hello ");
#if DEBUG
Console.WriteLine("World!");
#endif
```

If you compile this program in the Debug configuration, which defines the DEBUG symbol, it will be as though your file looked like this:

```
Console.WriteLine("Hello ");
Console.WriteLine("World!");
```

But if you compile this program in the Release configuration, which does not define the DEBUG symbol, it will be as though your file looked like this:

```
Console.WriteLine("Hello ");
```

This allows your code to compile in different ways for different situations. Using symbols for different configurations (like DEBUG) is common, as are symbols for different operating systems (#if WINDOWS or #if LINUX).

You should keep conditional compilation like this to a minimum. The more you do, the more configurations you must test before a release.

There is also #else and #elif, which are like else and else if in C# code:

```
#if WINDOWS
Console.WriteLine("Hello Windows!");
```