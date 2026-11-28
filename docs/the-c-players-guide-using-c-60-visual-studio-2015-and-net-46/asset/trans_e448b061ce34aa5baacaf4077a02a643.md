

## "The best overloaded method match for ‘X’ has some invalid arguments"

Like the previous error, this means you’re not calling a method correctly. Unlike the previous error, this one means that you’ve got the right number of parameters, but they aren’t the right types. Go back and check that the types of all of your parameters match.

Sometimes, to fix this problem, all you need to do is add in a cast to the correct type.

## General Tips for Handling Errors

We can’t cover all possible compiler errors here. There are just too many of them. Microsoft lists over 800 different compiler errors that could come up! And that doesn’t even begin to look at the many root causes and possible fixes for those problems.

One of the key parts of making software is knowing how to find and fix your own problems. Think about it: you’re making software that no one else has ever made before! That’s cool, but that means you’re going to run into problems that no one else has ran into before. So it is critical that you know how to deal with any and every error that comes up in your code.

So in this section, I’ll outline a few guiding principles that should keep you going, even when you have no clue how to fix the problem.

## Ensure that You Understand What the Error Says

Look at the error message. Does each word in the error make sense, or is there something there that you don’t understand? Do you understand each of the phrases in the error? For instance, take the following error message:

Access modifiers are not allowed on static constructors

When you see this, stop and think: do you know what an access modifier is? (If not, see Chapter 18) Do you know what a static constructor is? (Also Chapter 18.) Once you know what all of the pieces mean, the solution is often pretty straightforward as well. This error is saying you need to remove the public keyword from this:

```
public static MyClass()
{
    // initialize the class here...
}
```

## Fix the Errors You Do Understand

There are times that a single actual problem causes lots of errors to show up in the list. If you get a large pile of errors, look through the list and fix one or two that you understand and recompile. Doing so might get rid of all of the errors.

Compiling happens in parts. If the compiler can’t get through one part because of an error and you fix it, it is also possible that when the compiler advances to the next part, additional errors might come up. Because of this, don’t worry if by fixing one error, extra errors appear to pop up. The error count shown to you doesn’t necessarily show the actual number of problems in your code.

## The Error May be in a Different Spot

Just because the error list takes you to a particular location, doesn’t mean that the error is actually right there. When you double-click on an error in the Error List, it takes you to the place that it realized there's a problem. That does not necessarily mean that the error is actually on that line.

Look around for other things that look out of place if nothing stands out to you.

## Use Microsoft's Documentation

It used to be that documentation for programming languages and their code libraries were really cryptic and poorly done. But Microsoft has done an excellent job describing everything that they've done with C# and the .NET Framework. They're an excellent source for figuring out what your error means. Check it out here: http://msdn.microsoft.com/en-us/library

## Use Other Programmers for Help

Programmers are usually willing to help each other when they run into problems. Programmers, by nature, like finding problems and fixing things. They're usually willing and interested in helping beginners (or pros) to learn, grow, and solve the problems they're running into.

I can't help but recommend stackoverflow.com as one of the best sites for overcoming software development problems. It's extremely well put together, and it is designed specifically for programming. In fact, in 99% of all cases, you won't even need to ask a question, because the question has already been asked. (Just be sure to read the FAQs before asking questions, because they sometimes throw a fit when you ask a question that isn't a "good fit.")

If all else fails, there's always the good old-fashioned Google search. Whatever problem you're running into, someone else out there has probably come across a similar problem before, and they've probably posted about it on the Internet. (Another thing programmers love doing.)

## Debugging Your Code

- **In a Nutshell**
- Debugging your code allows you to take a detailed look at how your program is executing. This gives you an easy way to see how things are going wrong.
- Describes the difference between running in debug mode and running in release mode.
- Describes how to analyze exceptions that occur while your code is running.
- Shows how to modify your code while the program is running.
- Describes how to set breakpoints in your code, which suspend the program when reached.
- Outlines how to step through your code to see how things change.

Once you get through any compiler errors like we discussed in the previous chapter, you can run your program. Even though we've gotten rid of all of the compiler errors, sometimes things go horribly wrong while your program is running. This could be a crash, or just that your program isn't doing what you thought it would. These are called runtime errors, and we'll talk about how to deal with them here.

Visual Studio gives us the ability to dig into our program while it is running to see what's going on, so that we can fix it. This feature is called debugging.

Debugging is extremely powerful and useful when things are going wrong. Your program is unique, so no one else can tell you what's going wrong specifically, but I can show you how to use the debugging tools so that you can find the problems yourself.

## Launching Your Program in Debug Mode

The first step is to make sure you start your program in debug mode. When the program is compiled and ran in debug mode (as opposed to "release" mode) it includes a whole lot of extra information in the EXE file. This extra information allows Visual Studio can keep track of what is currently being executed. This extra information slows down your program and makes the EXE file significantly larger, but it makes finding problems in your code much easier. Of course, when you're done constructing your program and you know it is bug free, you can build it in release mode and sell it!

Your program has to be compiled in debug mode or you won't be able to easily debug it.

When we first made a program back in Chapter 3, we discussed how you could start your program by pushing F5 or Ctrl + F5. If you want to be able to debug your program, it will be important to use F5, or choose Debug > Start Debugging... from the menu. If you start it in release mode (Ctrl + F5) you won't be able to debug.

## Viewing Exceptions

When your program is running in debug mode, if an unhandled exception is thrown, rather than dying, your program will pause and the computer will switch back to Visual Studio for you to take a look at it. You've probably seen this by now, but below is a screenshot that shows what this looks like:

![](img/f8c658c2bf3b68fbf00736bc7c8cd94b_328_0.png)

Visual Studio will mark the line that the exception or error occurred at in yellow, and it will bring up the Exception popup. On this popup, you'll see the specific name of the exception that occurred (DivideByZeroException, in the screenshot above) along with the text description of the problem. Ideally, this text would have a lot of useful details, but unfortunately, it's often kind of vague.

The dialog also brings up some troubleshooting tips, including “Get general help for this exception” and “Search for more Help Online....” Both of these are so generic that they’re usually not very helpful. Also on this popup is the View Detail... link, which brings up all of this same information, and more (that we'll still talk about in a minute) in a dialog.

When the Exception dialog comes up, Visual Studio is giving you a chance to take a detailed look at the problem so that you can figure out what went wrong and fix it. All of the tools that are available in debug mode are there to assist you in doing this. Sometimes, you'll be able to edit your code while the program is still running, fix the problem, and continue on. In other cases though, once you reach this point, the computer won't be able to continue on and you'll need to restart to check your fixes.

## Looking at Local Variable Values

When the program is stopped, you'll have the chance to see what state your program is currently in. One of the most useful features available is that you can hover over any variable and see its current value.

If the variable is an object, you'll be able to hover over it, and then in the little popup, you'll be able to dig down and see all of the details and current state of the object, including its private variables. If a particular class is a derived class, you'll also have the ability to dig down to the base class, so everything you want to know about an object's state will be visible.

Note that this information is also available in the Locals Window. In many cases, this window will already be open for you, down towards the bottom, where the Error List is. If you don't see it anywhere in Visual Studio, you can open it up by going to Debug > Windows > Locals.

## The Call Stack

The call stack is one of the most useful tools that you'll have to help you figure out what happened. The call stack tells you what method called the current method. And yes, this is directly related to the stack that we described in Chapter 16.

The problem is sometimes caused, not by the method that you are inside of, but by the calling method instead. You can use the Call Stack Window to see what methods have been called to get you to there.

Like the Locals Window, the Call Stack Window is usually already visible when you're debugging, but if it is not, it can be opened by choosing Debug > Windows > Call Stack from the menu. The Call Stack Window looks like this:

![](img/f8c658c2bf3b68fbf00736bc7c8cd94b_329_0.png)

The method that you're currently in is at the top. (DoSomethingElse, in this case.) Each line below that shows the method that called it. (DoSomethingElse was called by DoSomething, which was called by Main.) You can click on one of those other lines and Visual Studio will jump over to that method, allowing you to see what state your variables are in over there.

## Editing Your Code While Debugging

In some cases, you will have the ability to edit your code while it is running and then continue running the program, exactly where you left off, with the edited code. I can't overstate how cool this

