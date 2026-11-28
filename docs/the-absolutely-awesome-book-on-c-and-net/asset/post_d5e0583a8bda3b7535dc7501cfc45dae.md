
catch block. The finally block executes after the try block successfully completes or when exiting the catch block i.e. either successfully or with an exception that might be thrown inside the catch block.

In the catch block, we usually need information about the exception which we are handling. To get this information, we use the following syntax:

```csharp
catch (Exception ex)
{
    // code can access exception details in variable ex
}
```

The type used (Exception in our case) specifies which exceptions will be caught by the catch block (all in our case, as Exception is the base type of all exceptions). Any exceptions that are not of the given type or its descendants, will not be caught.

We can even add multiple catch blocks to a single try block. In this case, the exception will be caught by the first catch block with matching exception type:

```csharp
catch (FileNotFoundException ex)
{
    // code will only handle FileNotFoundException and its descendants
}
catch (Exception ex)
{
    // code will handle all the other exceptions
}
```

In C# 6, support for exception filters was added which can be used to further restrict when an exception will be caught by a specific catch block:

```csharp
catch (ArgumentException ex) when (ex.ParamName == "input")
{
    // code will only handle ArgumentException for parameter named "input"
}
```

All of this allows us to handle different types of exceptions in different ways. We can recover from expected exceptions in a very specific way, for example:

- If a user selected a non-existing or invalid file, we can allow her/him to select a different file or cancel the action.
- If a network operation timed out, we can retry it or invite the user to check her/his network connectivity.

For remaining unexpected exceptions, e.g. a NullReferenceException caused by a bug in code, we can show the user a generic error message, giving him an option to report the error, or log the error automatically without user intervention.

It is also very important to avoid swallowing exceptions:

```
catch (Exception ex)
{
}
```

Doing this is bad for both the user and the developer. The user might incorrectly assume that an action succeeded, whereas it failed silently or did not complete. The developer will not get any information about the exception, not being aware that she/he might need to fix something in the application.

Silently hiding errors is only appropriate in very specific scenarios, for example to catch exceptions thrown when attempting to log an error in the handler for unexpected exceptions. Even if we attempted to log this new error or retried logging the original error, there is a high probability that it would still fail. Silently aborting is probably the lesser evil in this case.

When writing exception-handling code, it is important to do it in the right place. You might be tempted to do it as close to the origin of the exception as possible, e.g. at the level of each individual method:

```
void MyMethod() {
    try {
        // actual method body
    }
    catch (Exception ex) {
        // exception handling code
    }
}
```

This is often appropriate for exceptions, which you can handle programmatically without any user interaction, i.e. your application can fully recover from the exception and still successfully complete the requested operation, and therefore the user does not need to know that the exception occurred at all.

However, if the requested action failed because of the exception, the user needs to know about it.

In a desktop application, it would technically be possible to show an error dialog from the same method where the exception originally occurred. But in the worst case, this could result in a cascade of error dialogs, because the methods called afterwards might also fail – e.g. they will not have the required data available:

```
void UpdatePersonEntity(PersonModel model)
{
    var person = GetPersonEntity(model.Id);
    ApplyChanges(person, model);
    Save(person);
}
```

Let us assume an unrecoverable exception is thrown inside GetPersonEntity (e.g., there is no PersonEntity with the given Id):

- GetPersonEntity will catch the exception and show an error dialog to the user.
- Because of the previous failure, ApplyChanges will fail to update the PersonEntity with the value of null, as returned by the first method. According to the policy of handling the exception where it happens, it will show a second error dialog to the user.
- Similarly, Save will also fail because of PersonEntity having null value, and will show the third error dialog in a row.

To avoid such situations, you should only handle the unrecoverable exceptions and show error dialogs in methods directly invoked by a user action. In a desktop application, these will typically be event handlers:

```csharp
private void SaveButton_Click(object sender, EventArgs e)
{
    try
    {
        UpdatePersonEntity(model); // shouldn't show any error dialogs
    }
    catch (Exception ex)
    {
        // show error dialog
    }
}
```

In contrast, UpdatePersonEntity and any other methods called by it should not catch any exceptions they cannot properly handle. Any exception will then bubble up to the event handler, which will show the only error dialog to the user.

This also works well in a web application.

In an MVC application, for example, the only methods directly invoked by the user are action methods in controllers. In response to unhandled exceptions, these methods can redirect the user to an error page instead of the regular one.

To make the process of catching unhandled exceptions in entry methods simpler, the .NET framework provides means for global exception handling. Although the details depend on the type of the application (desktop/web), the global exception handler is always called if the exception is not handled in the outermost method, as the last chance to prevent the application from crashing.

In WPF, a global exception handler can be hooked up to the application's DispatcherUnhandledException event:

```csharp
public partial class App : Application
{
    public App()
    {
        DispatcherUnhandledException += App_DispatcherUnhandledException;
    }
}
```

```
private void App_DispatcherUnhandledException(object sender,
    DispatcherUnhandledExceptionEventArgs e)
{
    var exception = e.Exception; // get exception
    // ...
    e.Handled = true; // prevent the application from crashing
    Shutdown(); // quit the application in a controlled way
}
```

In ASP.NET, the global exception handler is convention based – a method named Application_Error in global.asax:

```
protected void Application_Error(object sender, EventArgs e)
{
    var exception = Server.GetLastError(); // get exception
    Response.Redirect("error"); // show error page to user
}
```

## What exactly should a global exception handler do?

From the user standpoint, it should display a friendly error dialog or error page with instructions on how to proceed, e.g. retry the action, restart the application, contact support, etc. For the developer, it is even more important to log the exception details for further analysis:

```
File.AppendAllText(logPath, exception.ToString());
```

Calling ToString() on an exception will return all its details, including the description and call stack in text format. This is the minimum amount of information you want to log. To make further analysis easier, you can include additional information, such as current time and any other useful information.

## SECTION X

### A Look into the Future

## Q86. What Functional programming features are supported in C#?

**Functional programming** is an alternative programming paradigm to the more popular and common object-oriented programming paradigm.

There are several key concepts that differentiate it from other programming paradigms. Let's start by providing definitions for the most common ones, so that we will recognize them when we see them applied throughout this chapter.

Basic building blocks of functional programs are **pure functions**. A pure function is defined by the two properties:

- Its result depends solely on the arguments passed to it. No internal or external state affects it.
- It doesn't cause any side effects. The number of times it is called will not change the program behavior.

Because of these properties, a function call can be safely replaced with its result. For example, to improve performance, we can cache the results of a computationally
