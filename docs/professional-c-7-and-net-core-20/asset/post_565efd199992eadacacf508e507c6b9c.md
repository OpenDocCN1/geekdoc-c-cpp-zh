
Suppose that you have a class named `ResourceGobbler`, which relies on the use of some external resource and implements `IDisposable`. If you want to instantiate an instance of this class, use it, and then dispose of it, you could do so like this:

```
var theInstance = new ResourceGobbler();
// do your processing
theInstance.Dispose();
```

Unfortunately, this code fails to free the resources consumed by `theInstance` if an exception occurs during processing, so you should write the code as follows using a `try` block (as covered in detail in Chapter 14):

```
ResourceGobbler theInstance = null;
try
{
    theInstance = new ResourceGobbler();
    // do your processing
}
finally
{
    theInstance?.Dispose();
}
```

## The using Statement

Using `try/finally` ensures that `Dispose` is always called on `theInstance` and that any resources consumed by it are always freed, even if an exception occurs during processing. However, if you always had to repeat such a construct, it would result in confusing code. C# offers a syntax that you can use to guarantee that `Dispose` is automatically called against an object that implements `IDisposable` when its reference goes out of scope. The syntax to do this involves the using keyword—though now in a very different context, which has nothing to do with namespaces. The following code generates IL code equivalent to the `try` block just shown:

```
using (var theInstance = new ResourceGobbler())
{
    // do your processing
}
```

The using statement, followed in brackets by a reference variable declaration and instantiation, causes that variable to be scoped to the accompanying statement block. In addition, when that variable goes out of scope, its `Dispose` method is called automatically, even if an exception occurs.

> NOTE The using keyword has multiple uses with C#. The using declaration is used to import namespaces. The using statement works with objects implementing IDisposable and invokes the Dispose method with the end of the using scope.

> NOTE With several classes both a Close and a Dispose method exist. If it is common to close a resource (such as a file and a database), both Close and Dispose have been implemented. Here, the Close method simply calls Dispose. This approach provides clarity in the use of these classes and supports the using statement. Not all classes only implement the Dispose method as we’re already used to it.

## Implementing IDisposable and a Destructor

The previous sections discussed two alternatives for freeing unmanaged resources used by the classes you create

- The execution of a destructor is enforced by the runtime but is nondeterministic and places an unacceptable overhead on the runtime because of the way garbage collection works.
- The IDisposable interface provides a mechanism that enables users of a class to control when resources are freed but requires discipline to ensure that Dispose is called.

If you are creating a finalizer, you should also implement the IDisposable interface. You implement IDisposable on the assumption that most programmers will call Dispose correctly, but implement a destructor as a safety mechanism in case Dispose is not called. Here is an example of a dual implementation:

```
public class ResourceHolder : IDisposable
{
   private bool _isDisposed = false;
   public void Dispose()
   {
      Dispose(true);
      GC.SuppressFinalize(this);
   }

   protected virtual void Dispose(bool disposing)
   {
      if (!_isDisposed)
      {
         if (disposing)
         {
            // Cleanup managed objects by calling their
            // Dispose() methods.
         }
         // Cleanup unmanaged objects

         _isDisposed = true;
      }
   }

   ~ResourceHolder()
   {
      Dispose(false);
   }

   public void SomeMethod()
   {
      // Ensure object not already disposed before execution of any method
      if (_isDisposed)
         throw new ObjectDisposedException("*ResourceHolder*");

      // method implementation...
   }
}
```

You can see from this code that there is a second protected overload of Dispose that takes one bool parameter—and this is the method that does all the cleaning up. Dispose(bool) is called by both the destructor and by IDisposable.Dispose. The point of this approach is to ensure that all cleanup code is in one place.

The parameter passed to Dispose(bool) indicates whether Dispose(bool) has been invoked by the destructor or by IDisposable.Dispose—Dispose(bool) should not be invoked from anywhere else in your code. The idea is this:

- If a consumer calls IDisposable.Dispose, that consumer is indicating that all managed and unmanaged resources associated with that object should be cleaned up.
- If a destructor has been invoked, all resources still need to be cleaned up. However, in this case, you know that the destructor must have been called by the garbage collector and you should not attempt to access other managed objects because you can no longer be certain of their state. In this situation, the best you can do is clean up the known unmanaged resources and hope that any referenced managed objects also have destructors that will perform their own cleaning up.

The _isDisposed member variable indicates whether the object has already been disposed of and ensures that you do not try to dispose of member variables more than once. It also enables you to test whether an object has been disposed of before executing any instance methods, as shown in SomeMethod. This simplistic approach is not thread-safe and depends on the caller ensuring that only one thread is calling the method concurrently. Requiring a consumer to enforce synchronization is a reasonable assumption and one that is used repeatedly throughout the .NET class libraries (in the Collection classes, for example). Threading and synchronization are discussed in Chapter 21, “Tasks and Parallel Programming.” Finally, IDisposable.Dispose contains a call to the method System.GC.SuppressFinalize. GC is the class that represents the garbage collector, and the SuppressFinalize method tells the garbage collector that a class no longer needs to have its destructor called. Because your implementation of Dispose has already done all the cleanup required, there’s nothing left for the destructor to do. Calling SuppressFinalize means that the garbage collector will treat that object as if it doesn’t have a destructor at all.

## IDisposable and Finalizer Rules

Learning about finalizers and the IDisposable interface you already learned the Dispose pattern and some rules on using these constructs. Because releasing resources is such an important aspect with managed code, the rules are summarized in this list:

- If your class defines a member that implements IDisposable, the class should also implement IDisposable
- Implementing IDisposable does not mean that you should also implement a finalizer. Finalizers create additional overhead with both creating an object and releasing the memory of the object as an additional pass from the GC is needed. You should implement a finalizer only if needed—for example, to release native resources. To release native resources, a finalizer is really needed.
- If a finalizer is implemented, you should also implement the interface IDisposable. This way the native resource can be released earlier, not only when the GC is finding out about the occupied resource.
- Within the finalization code implementation, don’t access objects that might have been finalized already. The order of finalizers is not guaranteed.
- If an object you use implements the IDisposable interface, call the Dispose method when the object is no longer needed. In case you’re using this object within a method, the using statement comes handy. In case you’re using this object as a member of the class, make the class implement IDisposable as well.

## UNSAFE CODE

As you have just seen, C# is very good at hiding much of the basic memory management from the developer, thanks to the garbage collector and the use of references. However, sometimes you will want direct access to memory. For example, you might want to access a function in an external (non-.NET) DLL that requires a pointer to be passed as a parameter (as many Windows API functions do), or possibly for performance reasons. This section examines the C# facilities that provide direct access to the content of memory.
