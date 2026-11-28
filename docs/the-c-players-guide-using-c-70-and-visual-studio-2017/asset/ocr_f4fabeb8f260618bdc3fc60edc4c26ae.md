using unmanaged memory and resources. When we do this, we can no longer count on garbage collection to clean up those resources and memory.

There may be times where we create our own unmanaged memory, but it is more common to use a pre-existing type that uses unmanaged memory. As an example, when we open a file (Chapter 29) we need to access unmanaged memory to get to the file system. Back then, we simply used the Close method when we were done with a file to free unmanaged memory and resources, but there's a better way.

Typically, types that access unmanaged memory will implement the IDisposable interface. These classes have a Dispose method which cleans up any unmanaged memory the object is using. We could directly call this method (in fact, the Close method we used with files does that) but there are some tricky issues that come up. For instance, if an exception is thrown while the file is open, the Close method may not get called, leaving the file open. Using what we already know, it is possible to write code to handle this, but C# provides a simpler way to handle this: the using statement.

A using statement (not to be confused with a using directive) will look something like this:

```
using (FileStream fileStream = File.OpenWrite("filename"))
{
    // Do work here...
}
```

When the ending curly brace is reached, the object inside of the parentheses in the using statement is disposed (the Dispose method is called) even if an exception is thrown in the middle of the block.

As you write code, be on the lookout for types that implement the IDisposable interface and dispose of them correctly when you're done using them. A using statement like this is a very readable and simple solution for doing this.

# Preprocessor Directives

Many languages, including C#, give you the ability to include instructions for the compiler within your code. These instructions are called preprocessor directives. (The C# compiler doesn't have a preprocessor like some languages, but it treats these preprocessor directives as though there is.)

These preprocessor directives all start with the # symbol, which tips you off to the fact that something is a preprocessor directive.

# #warning and #error

Two simple preprocessor directives are the #warning and #error directives, which give you the ability to make the compiler emit a warning or error with a specific message. While the compiler typically only generates errors or warnings when it detects a problem, this allows you to force it to happen.

You're probably wondering why you'd ever do that, and that's a great question. I sometimes will put in a #warning directive to remind myself that I need to still fix something. Because it shows up any time I compile, it's unlikely I'd forget about it. (There are plenty of other ways to do this, by the way.)

To add in a #warning or #error directive, you'd simply add something like this to your code:

```
#warning Enter whatever message you want after.
#error This text will show up in the Errors list if you try to compile.
```

# #region and #endregion

The #region and #endregion directives allow you to add little regions to your code, which Visual Studio then allows you to collapse and expand. This is one potential way to group related methods or instance variables (or anything else) within a type, and allow you to collapse and hide each group on the fly.