
search would continue even further upward until an appropriate catch block handler is found or it escapes the program entry point, in which case, the program would end in a crash.

Fortunately, this code now handles such errors, so the search ends at our catch block.

Once the code within the catch block runs, execution will resume after the try/catch block.

If a try block has many statements and the first throws an exception, the rest of the code will not run. It is crucial to pick the right section of code to place in your try blocks, but smaller is usually better.

## Handling Specific Exception Types

Our catch block above handles all possible exception types. That's not usually what you want. It is generally better to be more specific about the kind of error. Handle only the types you can recover from and handle different error types differently.

If we look at the documentation for Convert.ToInt32(string), we see that it might throw a System.FormatException or a System.OverflowException. The FormatException class occurs when the text is not numeric, and OverflowException occurs when the number is too big to store in an int. It makes sense to handle these in different ways. We can modify our catch block into the following:

```csharp
try
{
    number = Convert.ToInt32(response);
}
catch (FormatException)
{
    number = -1;
    Console.WriteLine($"I do not understand '{response}'.");
}
catch (OverflowException)
{
    number = -1;
    Console.WriteLine($"That number is too big!");
}
```

This code defines two separate catch blocks associated with a single try block, one for each of the ways Convert.ToInt32 can fail. Doing so allows us to treat each error type differently.

When looking for an exception handler, the order matters. FormatException and OverflowException are distinct exception types, but consider this code:

```csharp
try { ... }
catch (FormatException) { ... }
catch (Exception) { ... }
```

The first block will handle a FormatException because it comes first. The second one will handle every other exception type because everything is derived from Exception.

A try/catch block does not need to handle every imaginable exception type. We could simply do the following if we wanted to:

```csharp
try { ... }
catch (FormatException) { ... }
```

This will catch `FormatException` objects but leave other errors for something else to address. Code that cannot reasonably resolve a specific problem type should not catch it.

## Using the Exception Object

An exception handler can use the exception object in its body if it needs to. To do so, add a name after the exception type in the `catch`'s parentheses:

```csharp
try { ... }
catch (FormatException e)
{
    Console.WriteLine(e.Message);
}
```

The `Exception` class defines a `Message` property, so all exception objects have it. Other exception types may add additional data that can be helpful, though neither `FormatException` nor `OverflowException` does this.

## THROWING EXCEPTIONS

Let's now look at the other side of the equation: creating and throwing new exceptions.

The first thing your code must do is recognize a problem. You will have to determine for yourself what counts as an unresolvable error in your code. But once you have detected such a situation, you are ready to create and throw an exception.

Exceptions are represented by any object whose class is `Exception` or a derived class. Creating an exception object is like making any other object; you use `new` and invoke one of its constructors. Once created, the next step is to throw the exception, which begins the process of finding a handler for it. These are often done in a single statement:

```csharp
throw new Exception();
```

The `new Exception()` part creates the exception object. The `throw` keyword is the thing that initiates the hunt of the call stack for a handler. In context, this could look something like this:

```csharp
Console.WriteLine("Name an animal.");
string? animal = Console.ReadLine();
if (animal == "snake") throw new Exception(); // Why did it have to be snakes?
```

The `Exception` class represents the most generic error in existence. With this code, all we know is that something went wrong. In general, you want to throw instances of a class derived from `Exception`, not `Exception` itself. Doing so allows us to convey what went wrong more accurately and enables handlers to be more specific about if and how to handle it.

There is a mountain of existing exception types that you can pick from, which represent various situations. Here are a few of the more common ones, along with their meanings.

| Exception Name | Meaning |
| --- | --- |
| NotImplementedException | "The programmer hasn't written this code yet." |
| NotSupportedException | "I will never be able to do this." |
| InvalidOperationException | "I can't do this in my current state, but I might be able to in another state." |
| ArgumentOutOfRangeException | "This argument was too big (too small, etc.) for me to use." |
| ArgumentNullException | "This argument was null, and I can't work with a null value." |
| ArgumentException | "Something is wrong with one of your arguments." |
| Exception | "Something went wrong, but I don't have any real info about it." |

Rather than using **new Exception()** earlier, we should have picked a more specific type. Perhaps **NotSupportedException** is a better choice:

```csharp
Console.WriteLine("Name an animal. ");
string? animal = Console.ReadLine();
if (animal == "snake") throw new NotSupportedException();
```

Most exception types also allow you to supply a message as a parameter, and it is often helpful to include one to help programmers who encounter it later:

```csharp
if (animal == "snake") throw new NotSupportedException("I have ophidiophobia.");
```

Depending on the exception type, you might be able (or even required) to supply additional information to the constructor.

If one of the existing exception types isn't sufficient to categorize an error, make your own by defining a new class derived from **Exception** or another exception class:

```csharp
public class SnakeException : Exception
{
    public SnakeException() { }
    public SnakeException(string message) : base(message) { }
}
```

Always use a meaningful exception type when you throw exceptions. Avoid throwing plain old **Exception**. Use an existing type if it makes sense. Otherwise, create a new one.

## THE FINALLY BLOCK

A **finally** block is often used in conjunction with **try** and **catch**. A **finally** block contains code that should run regardless of how the flow of execution leaves a **try** block, whether that is by typical completion of the code, throwing an exception, or an early return:

```csharp
try
{
    Console.WriteLine("Shall we play a game?");
    if (Console.ReadLine() == "no") return;
    Console.WriteLine("Name an animal. ");
    string? animal = Console.ReadLine();
    if (animal == "snake") throw new SnakeException();
}
catch (SnakeException) { Console.WriteLine("Why did it have to be snakes?"); }
finally
{
    Console.WriteLine("We're all done here.");
}
```

There are three ways to exit the `try` block above; the `finally` block runs in all of them. If the early return on line 4 is encountered, the `finally` block executes before returning. If the end of the `try` block is reached through normal execution, the `finally` block is executed. If a `SnakeException` is thrown, the `finally` block executes after the `SnakeException` handler runs. If this code threw a different exception not handled here, the `finally` block still runs before leaving the method to find a handler.

The purpose of a `finally` block is to perform cleanup reliably. You know it will always run, so it is a good place to put code that ensures things are left in a good state before moving on. As such, it is not uncommon to have just a `try` and a `finally` with no `catch` blocks at all.

## EXCEPTION GUIDELINES

Let's look at some guidelines for throwing and catching exceptions.

### What to Handle

Any exception that goes unhandled will crash the program. In general, this means you should have a bias for catching exceptions instead of letting them go. But exception handling code is more complicated than code that does not. Code understandability is also valuable.

Catching exceptions is especially important in products where failure means loss of human life or injury versus a low-stakes utility that will almost always be used correctly. In these low-stakes, low-risk programs, skipping some or all the exception handling could be an acceptable choice. Every program we made so far could arguably fit into this category.

Still, handling exceptions allows a program to deal with strangeness and surprises. Code that does this is *robust*. Even if nobody dies from a software crash, your users will appreciate it being robust. With exception handling knowledge, you should have a bias for doing it, not skipping it.

### Only Handle What You Can Fix

If an exception handler cannot resolve the problem represented by the exception, the handler should not exist. Instead, the exception should be allowed to continue up the call stack, hoping that something farther up has meaningful resolution steps for the problem. This is a counterpoint to the previous item. If there is no recourse for an error, it is reasonable for the program to end.

There are some allowances here. Sometimes, a handler will repair or address what it can (even just logging the problem) while still allowing the exception to continue (described later).

### Use the Right Exception Type

An exception's type (class) is the simplest way to differentiate one error category from another. By picking the right exception type when throwing exceptions (making your own if needed), you make life easier when handling exceptions.
