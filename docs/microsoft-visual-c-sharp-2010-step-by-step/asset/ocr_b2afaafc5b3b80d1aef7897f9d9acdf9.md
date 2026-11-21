It just so happens that the StreamReader class implements the IDisposable interface, and its Dispose method calls Close to the stream. You can employ a using statement as a clean, exception-safe, and robust way to ensure that a resource is always released. This approach solves all of the problems that existed in the manual try/finally solution. You now have a solution that

+   - Scales well if you need to dispose of multiple resources.
+   - Doesn't distort the logic of the program code.
+   - Abstracts away the problem and avoids repetition.
+   - Is robust. You can't use the variable declared inside the using statement (in this case, reader) after the using statement has ended because it's not in scope anymore—you'll get a compile-time error.

# Calling the Dispose Method from a Destructor

When writing a class, should you write a destructor or implement the IDisposable interface? A call to a destructor will happen, but you just don't know when. On the other hand, you know exactly when a call to the Dispose method happens, but you just can't be sure that it will actually happen, because it relies on the programmer remembering to write a using statement. However, it is possible to ensure that the Dispose method always runs by calling it from the destructor. This acts as a useful backup. You might forget to call the Dispose method, but at least you can be sure that it will be called, even if it's only when the program shuts down.

Here's an example of how to do this:

```
class Example : IDisposable
{
    private Resource scarce; // scarce resource to manage and dispose of
    private bool disposed = false; // flag to indicate whether the resource
    // has already been disposed of
    ...
    Example()
    {
        Dispose();
    }
    public virtual void Dispose()
    {
        if (this.disposed)
        {
            try
            {
                // release scarce resource here
            }
            finally
            {
                this.disposed = true;
                GC.SuppressFinalize(this);
            }
        }
    }
}
```