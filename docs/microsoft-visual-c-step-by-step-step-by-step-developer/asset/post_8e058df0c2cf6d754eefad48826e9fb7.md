

this.disposed = true;
GC.SuppressFinalize(this);
}
}

The purpose of the lock statement is to prevent the same block of code from being run at the same time on different threads. The argument to the lock statement (this in the preceding example) should be a reference to an object. The code between the curly braces defines the scope of the lock statement. When execution reaches the lock statement, if the specified object is currently locked, the thread requesting the lock is blocked, and the code is suspended at this point. When the thread that currently holds the lock reaches the closing curly brace of the lock statement, the lock is released, enabling the blocked thread to acquire the lock itself and continue. However, by the time this happens, the disposed field will have been set to true, so the second thread will not attempt to perform the code in the if (!disposed) block.

Using locks in this manner is safe but can impair performance. An alternative approach is to use the strategy described earlier in this chapter, whereby only the repeated disposal of managed resources is suppressed. (It is not exception-safe to dispose of managed resources more than once; you will not compromise the security of your computer, but you might affect the logical integrity of your application if you attempt to dispose of a managed object that no longer exists.) This strategy implements overloaded versions of the Dispose method; the using statement calls Dispose(), which in turn runs the statement Dispose(true), while the finalizer invokes Dispose(false). Managed resources are freed only if the parameter to the overloaded version of the Dispose method is true. For more information, refer to the example in the section "Calling the Dispose method from a finalizer."

The purpose of the using statement is to ensure that an object is always discarded, even if an exception occurs while it's being used. In the final exercise in this chapter, you'll verify that this is the case by generating an exception in the middle of a using block.

## To verify that an object is disposed of after an exception

- 1. Display the Program.cs file in the Code and Text Editor window.
- 2. Modify the statement that calls the Divide method of the Calculator object as shown in bold:

```
static void doWork()
{
    using (Calculator calculator = new Calculator())
    {
        Console.WriteLine($"120 / 0 = {calculator.Divide(120, 0)}");
    }
    Console.WriteLine("Program finishing");
}
```

The amended statement attempts to divide 120 by 0.

- 3. In the Main method, change the catch statement to catch the InvalidOperationException exception:

```csharp
static void Main(string[] args)
{
    try
    {
        doWork();
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine(ex.Message);
    }

    GC.Collect();
    GC.WaitForPendingFinalizers();
}
```

This modification allows the DivideByZeroException exception thrown by the doWork method to remain unhandled, so you can see the effect this situation has on the garbage collector.

- 4. On the Debug menu, select Start Without Debugging.

As you might have anticipated, the application throws a DivideByZeroException exception.

- 5. Verify that the message Calculator being disposed appears after the unhandled exception in the console window when the program terminates. Garbage collection has still occurred.

![](img/9e8943a8ec32fe260d556824a524bdf0_387_0.png)

- 6. In the console window, press Enter and return to Visual Studio 2022.

## Handling asynchronous disposal

The Dispose method of the IDisposable interface is synchronous. If resource disposal takes a significant amount of time, the thread calling the Dispose method will be blocked until disposal is complete. If this is the thread that handles the user interface, then your application can become unresponsive and frustrating to use. You can implement asynchronous disposal.

To indicate that an object should be disposed asynchronously, you use the await operator with the using statement that creates the resource, like this:

```
await using (BigDisposableType myObject = new BigDisposableType())
{
    ...
}
```

While the object is being disposed, at the end of the using block, the current thread will be freed to perform other work. When the disposal is complete, the thread can switch back to the first statement after the closing brace.

> Note You’ll learn more about the await operator and asynchronous operations, and ensuring that apps remain responsive, in Chapter 24, “Improving response time by performing asynchronous operations.”

To support asynchronous disposal, the class must implement the IAsyncDisposable interface. This interface exposes a single method: DisposeAsync. This method has a similar purpose to the Dispose method in the IDisposable interface; you use it to release resources created by the object. A common implementation pattern for the DisposeAsync method is to delegate asynchronous disposal of large resources to another method, typically named DisposeAsyncCore, and then use the Dispose method of the IDisposable interface to release any other objects:

```
class BigDisposableType : IDisposable, IAsyncDisposable
{
    private bool disposed = false;
    ...

    public void Dispose()
    {
        if (!(this.disposed))
        {
            // Perform synchronous disposal logic
            ...
        }

        this.disposed = true;
        GC.SuppressFinalize(this);
    }

    public async ValueTask DisposeAsync()
    {
        await this.DisposeAsyncCore();
        this.Dispose();
    }

    private Task DisposeAsyncCore()
    {
        // Dispose of large objects asynchronously
        ...
    }
}
```

Chapter 24 covers the ins and outs of asynchronous operations in much more detail.

## Summary

In this chapter, you saw how the garbage collector works and how .NET uses it to dispose of objects and reclaim memory. You learned how to write a finalizer to clean up the resources used by an object when memory is recycled by the garbage collector. You also saw how to use the using statement to implement exception-safe disposal of resources and how to implement the IDisposable interface to support this form of object disposal.

- If you want to continue to the next chapter, keep Visual Studio 2022 running and turn to Chapter 15, “Implementing properties to access fields.”
- If you want to exit Visual Studio 2022 now, on the File menu, select Exit. If you see a Save dialog, select Yes and save the project.

## Quick reference

| To | Do this |
|---|---|
| Write a finalizer | Write a method whose name is the same as the name of the class and is prefixed with a tilde (~). The method must not have an access modifier (such as public) and cannot have any parameters or return a value. For example:<br>class Example<br>{<br>    ~Example()<br>    {<br>        ...<br>    }<br>} |
| Call a finalizer | You can’t call a finalizer. Only the garbage collector can call a finalizer. |
| Force garbage collection (not recommended) | Call GC.Collect. |
| Release a resource at a known point in time (but at the risk of resource leaks if an exception interrupts the execution) | Write a disposal method (a method that disposes of a resource) and call it explicitly from the program. For example:<br>class TextReader<br>{<br>    ...<br>    public virtual void Close()<br>    {<br>        ...<br>    }<br>}<br>class Example<br>{<br>    void Use()<br>    {<br>        TextReader reader = ...;<br>        // use reader<br>        reader.Close();<br>    }<br>} |
| Support exception-safe disposal in a class | Implement the IDisposable interface. For example:<br>class SafeResource : IDisposable<br>{<br>    public void Dispose()<br>    {<br>        // Dispose resources here<br>    }<br>} |
| Implement exception-safe disposal for an object that implements the IDisposable interface | Create the object in a using statement. For example:<br>using (SafeResource resource = new SafeResource())<br>{<br>    // Use SafeResource here<br>    ...<br>} |

