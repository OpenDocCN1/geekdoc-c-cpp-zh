# # Exception Filters

Sometimes, exception types are not quite fine-grained enough. For example, some libraries will reuse the same exception class, but include an error code or use different text in the `Message` property of the exception to indicate subtly different errors. If all of these errors are the same type, it gets harder to separate out the different error types to handle (or not handle) in different ways.

One option is to catch the exception, check for certain conditions and handle the things you want, and then rethrow anything left over:

```
try
{
    throw new Exception("Message");
}
catch(Exception e)
{
    if (e.Message == "Message") { Console.WriteLine("I caught an exception."); }
    else { throw; }
}
```

The above is called "rethowing the exception." It allows you to throw the exact same exception that was caught, with one caveat. The exception's stack trace ends up changing, so that its location now refers to the location where it was rethrown, rather than where it was thrown from originally. This can make it tough to track down the original problem.

The other way to handle this is with exception filters. Exception filters allow you to add a bit of code to a catch block that can be used to filter whether an exception is actually caught or not. The syntax is similar to an if-statement, but uses the `when` keyword instead:

```
try
{
    throw new Exception("Message");
}
catch(Exception e) when (e.Message == "Message")
{
    Console.WriteLine("I caught an exception.");
}
```

This approach is preferable to filtering by placing an if-statement inside of the catch block. The exception filter syntax is usually clearer, and does not cause the exception's stack trace to be changed.

# ## Some Rules about Throwing Exceptions

When you are throwing exceptions, there are a few guiding principles that you should try to follow. Throwing exceptions can really do some crazy things to the flow of execution in your program, and so we want to take care to prevent bad things from happening when you do so.

At a bare minimum, you should not leave resources open that were opened before the exception was thrown. They should be closed or cleaned up first. This can usually be handled in a `finally` clause. But at a minimum, make sure that your program is still in a safe state.

Second, you want to revert back to the way things were before the problem occurred, so that once the error has been handled, people know the system is still in a valid state. A `finally` block can do this too.

Lastly, if you can avoid throwing an exception in the first place, that is what you should do.