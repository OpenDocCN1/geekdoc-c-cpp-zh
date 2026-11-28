
The method is supposed to return an int. If the value of a is less than 10, a value is returned (0). But if a is 10 or higher, it skips that return statement and gets to the end of the method without returning anything.

To solve this problem, you need to analyze your code to find what paths through your code are failing to return a value, and add it in. One possible way to fix the problem from the code above is:

```
public int DoSomething(int a)
{
    if (a < 10)
        return 8;

    return a;
}
```

## "The type or namespace name 'x' could not be found"

As soon as you start trying to use someone else's code or code in other projects that you've created, or even just putting things in different folders or namespaces, you're going to run into this error.

You'll see this error with something like this:

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Example
{
    class Program
    {
        static void Main(string[] args)
        {
            MissingClass c = new MissingClass(); // Error here
        }
    }
}
```

This means that the compiler is running into a type name (MissingClass, in this case) that it can't find.

It's possible that you just misspelled something. Easy fix.

It is also possible that it is spelled correctly, and that the problem is a little deeper. When you get this error, you'll see that it also says “are you missing a using directive or an assembly reference?”. The compiler is pointing you at the two most common causes of this problem.

It is either a missing using directive or a missing assembly/DLL reference. To tell the two apart, think about where the code is that you are trying to refer to. Is it something you wrote? Something in the project that you’re currently working on? If so, then it is probably just missing a using directive. The details about what’s going on with missing using directives and how to fix them are covered in Chapter 27, but in short, all you need to do is figure out what namespace the missing type is in and add a new using directive at the top of your file:

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using BlackHole.CodeEatingGravity; // Add the appropriate namespace here

{
class Program
{
    static void Main(string[] args)
    {
        MissingClass c = new MissingClass();
    }
}
```

If you don't think the compiler knows where the code is because it is in a different project, DLL, or library that you haven't told it about, you'll need to add a reference to the missing assembly, which is discussed in Chapter 46. Even after you've added a reference to the project, you'll also need to add in a using directive to access the type in most cases.

## "No overload for method 'X' takes N arguments"

If you see this error, it means that you're not calling a method with the correct number of arguments. Keep in mind that a method could be overloaded, meaning that there are multiple methods with the same name. You'll want to make sure you get the one you want. Double-check to see what parameters are needed for the method you are trying to call.

In some cases, you may also see this error if you've got parentheses in the wrong spot or if they're missing, so if you think you've supplied the right number of parameters, double-check your parentheses.

## "The best overloaded method match for 'X' has some invalid arguments"

Like the previous error, this means you're not calling a method correctly. Unlike the previous error, this one means that you've got the right number of parameters, but they aren't the right types. Go back and check that the types of all of your parameters match.

Sometimes, to fix this problem, all you need to do is add in a cast to the correct type.

## General Tips for Handling Errors

We can't cover all possible compiler errors here. There are just too many of them. Microsoft lists over 800 different compiler errors that could come up! And that doesn't even begin to look at the many root causes and possible fixes for those problems.

One of the key parts of making software is knowing how to find and fix your own problems. Think about it; you're making software that no one else has ever made before! That's cool, but that means you're going to run into problems that no one else has run into before. So it is critical that you know how to deal with any and every error that comes up in your code.

So in this section, I'll outline a few guiding principles that should keep you going, even when you have no clue how to fix the problem.

### Ensure That You Understand What the Error Says

Look at the error message. Does each word in the error make sense, or is there something there that you don't understand? Do you understand each of the phrases in the error? For instance, take the following error message:

```
Access modifiers are not allowed on static constructors
```

When you see this, stop and think: do you know what an access modifier is? (If not, see Chapter 18). Do you know what a static constructor is? (Also Chapter 18.) Once you know what all of the pieces mean, the solution is often pretty straightforward as well. This error is saying you need to remove the public keyword from this:

```
public static MyClass()
{
    // initialize the class here...
}
```

### Fix the Errors You Do Understand

There are times that a single actual problem causes lots of errors to show up in the list. If you get a large pile of errors, look through the list and fix one or two that you understand and recompile. Doing so might get rid of _all_ of the errors.

Compiling happens in parts. If the compiler can't get through one part because of an error and you fix it, it is also possible that when the compiler advances to the next part, additional errors might come up. Because of this, don't worry if by fixing one error, extra errors appear to pop up. The error count shown to you doesn't necessarily show the actual number of problems in your code.

### The Error May be in a Different Spot

Just because the error list takes you to a particular location, doesn't mean that the error is actually right there. When you double-click on an error in the Error List, it takes you to the place that it realized there's a problem. That does not necessarily mean that the error is actually on that line. Look around for other things that look out of place if nothing stands out to you.

### Use Microsoft's Documentation

It used to be that documentation for programming languages and their code libraries were really cryptic and poorly done. But Microsoft has done an excellent job describing everything that they've done with C# and the .NET Platform. They're an excellent source for figuring out what your error means. Check it out here: http://msdn.microsoft.com/en-us/library

### Use Other Programmers for Help

Programmers are usually willing to help each other when they run into problems. Programmers, by nature, like finding problems and fixing things. They're usually willing and interested in helping beginners (or pros!) to learn, grow, and solve the problems they're running into.

I can't help but recommend stackoverflow.com as one of the best sites for overcoming software development problems. It's extremely well put together, and it is designed specifically for programming. In fact, in 99% of all cases, you won't even need to ask a question, because the question has already been asked. (Just be sure to read the FAQs before asking questions, because they sometimes throw a fit when you ask a question that isn't a "good fit.")

If all else fails, there's always the good old-fashioned Google search. Whatever problem you're running into, someone else out there has probably come across a similar problem before, and they've probably posted about it on the Internet. (Another thing programmers love doing.)

## Debugging Your Code

### In a Nutshell

- Debugging your code allows you to take a detailed look at how your program is executing. This gives you an easy way to see how things are going wrong.
- Describes the difference between running in debug mode and running in release mode.
- Describe how to analyze exceptions that occur while your code is running.
- Shows how to modify your code while the program is running.
- Describes how to set breakpoints in your code, which suspends the program when reached.
- Outlines how to step through your code to see how things change.

Once you get through any compiler errors like we discussed in the previous chapter, you can run your program. Even though we’ve gotten rid of all of the compiler errors, sometimes things go horribly wrong while your program is running. This could be a crash, or just that your program isn’t doing what you thought it would. These are called runtime errors, and we’ll talk about how to deal with them here.

Visual Studio gives us the ability to dig into our program *while it is running* to see what’s going on, so that we can fix it. This feature is called **debugging**.

Debugging is extremely powerful and useful when things are going wrong. Your program is unique, so no one else can tell you what’s going wrong specifically, but I can show you how to use the debugging tools so that you can find your problems yourself.

### Launching Your Program in Debug Mode

The first step is to make sure you start your program in debug mode. When the program is compiled and run in debug mode (as opposed to “release” mode) it includes a whole lot of extra information in the EXE file. This extra information allows Visual Studio to keep track of what is currently being executed. This extra information slows down your program and makes the EXE file significantly larger, but it makes finding problems in your code much easier. Of course, when you’re done constructing your program and you know it is bug free, you can build it in release mode and sell it!

Your program has to be compiled in debug mode or you won’t be able to easily debug it.
