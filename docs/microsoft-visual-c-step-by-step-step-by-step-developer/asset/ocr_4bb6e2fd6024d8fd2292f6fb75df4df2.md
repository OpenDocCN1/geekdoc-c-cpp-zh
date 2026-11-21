In your application, you can catch the AggregateException exception and then iterate through this collection and perform any necessary processing.

To help you, the AggregateException class provides the Handle method. The Handle method takes a Func<Exception, bool> delegate, which references a method that takes an Exception object as its parameter and returns a Boolean value. When you call Handle, the referenced method runs for each exception in the collection in the AggregateException object. The referenced method can examine the exception and take the appropriate action. If the referenced method handles the exception, it should return true. If not, it should return false. When the Handle method completes, any unhandled exceptions are bundled together into a new AggregateException exception, and this exception is thrown. A subsequent outer exception handler can then catch this exception and process it.

The code fragment that follows shows an example of a method that can be registered with an AggregateException exception handler. This method simply displays the message Division by zero occurred if it detects a DivideByZeroException exception, or the message Array index out of bounds if an IndexOutOfRangeException exception occurs. Any other exceptions are left unhandled.

```
private bool handleException(Exception e)
{
    if (e is DivideByZeroException)
    {
        displayErrorMessage("Division by zero occurred");
        return true;
    }
    if (e is IndexOutOfRangeException)
    {
        displayErrorMessage("Array index out of bounds");
        return true;
    }
    return false;
}
```

When you use one of the Task wait methods, you can catch the AggregateException exception and register the handleException method, like this:

```
try
{
    Task first = Task.Run(...);
    Task second = Task.Run(...);
    Task.WaitAll(first, second);
}
catch (AggregateException ae)
{
    ae.Handle(handleException);
}
```

If any of the tasks generate a DivideByZeroException or IndexOutOfRangeException exception, the handleException method will display an appropriate message and acknowledge the exception as handled. Any other exceptions are classified as unhandled and will propagate out from the AggregateException exception handler in the customary manner.