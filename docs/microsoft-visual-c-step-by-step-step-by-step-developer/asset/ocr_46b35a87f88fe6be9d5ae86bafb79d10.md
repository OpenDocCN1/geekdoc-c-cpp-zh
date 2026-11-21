You cannot depend on when the finalizer runs, or even that it will run. When the application finishes, any objects that have not been finalized may simply be discarded and their finalizers not run. You can force the garbage collector to execute finalizers in your code, but this is absolutely not recommended. For this reason, finalization code should be concerned only with releasing resources. Never include any critical application logic in a finalizer.

> **Important** C# finalizers are not C++ destructors, and you shouldn't expect them to behave as such.

Internally, the C# compiler automatically translates a finalizer into an override of the Object.Finalize method. The compiler converts this finalizer:

```
```
class FileProcessor
{
    ~FileProcessor()
    {
        // your code goes here
    }
}
```
```

into this:

```
```
class FileProcessor
{
    protected override void Finalize()
    {
        try
        {
            // your code goes here
        }
        finally
        {
            base.Finalize();
        }
    }
}
```
```

The compiler-generated Finalize method contains the finalizer body within a try block, followed by a finally block that calls the Finalize method in the base class. (The try and finally keywords are described in Chapter 6, “Managing errors and exceptions.”) This ensures that a finalizer always calls its base-class finalizer, even if an exception occurs during the finalizer code.

> **Important** Only the compiler can make this translation. You can’t write your own method to override Finalize, and you can’t call Finalize yourself.