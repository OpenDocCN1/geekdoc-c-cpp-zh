
or for use by another application. And while I’m at it, I’ll release any unmanaged resources that I’m holding.”

Remember, the garbage collector runs when managed memory becomes scarce; it does not run because files and database connections are becoming unavailable. A relatively long time may pass between when an object becomes eligible for garbage collection and when garbage collection is actually performed. Hence the benefit of calling Dispose, which performs cleanup right away.

In some cases, calling Dispose is not provided only for the benefit of an application; sometimes calls to Dispose are necessary for the health of the system. For instance, forgetting to call the Dispose method for a Graphics object can cause a program to crash because all instances of a critical resource (a native device context) are busy. This happens when you create a set of graphics objects by calling the CreateGraphics method multiple times without a corresponding call to the Dispose method to allow cleanup. The documentation makes it clear that you must call the Dispose method when you are done drawing. The Dispose method frees the native device context wrapped within the Graphics class.

Some classes implement a Close method in addition to, or in lieu of, a Dispose method. Such is the case with a variety of data reading and writing classes with files, XML, and some database classes. For these classes, no call to the Dispose method is needed after a call to a Close method.

As a rule, the IDisposable interface enables a class to provide a standard method that the application can call to allow a class to free critical resources. There is just one problem: What if Dispose is not called? That is why there is Finalize; the routine that is called by the garbage collector.

### 1.2.6.3 Finalize: The Last Bastion of Defense

As we mentioned, when implementing a class that owns a resource other than managed memory (i.e., a resource that requires custom cleanup) you can implement two methods: Dispose and Finalize. The first method, Dispose, provides the public method to be called from users of the class, as already discussed. For most cases, that is the only function called.

There is a potential problem, however. The presence of Dispose suggests that cleanup is required. But what happens if that method does not get called? What happens to the resource? The architects of the .NET garbage collector asked themselves that question as well. One approach might have been for the system to detect that the Dispose method had not been called and to initiate the call itself. With that approach, however, the system has to second-guess both the class implementer and the class user.

Instead, we have the Finalize method, which provides a last-chance handler for cleanup right before the garbage collector frees memory. Since Finalize is called by the garbage collector, the concept of “timely” freeing of resources is inapplicable and even dangerous. Consider an object that holds a reference to a file that has been opened for exclusive use; a reference that has not been shared. Since the object that holds the only reference to the file object is now unreachable, the file object is also unreachable. Therefore, the garbage collector will be calling the file object’s Finalize method, causing the file to close and to free its resources. And so there is no reason for your object to call the file object’s Dispose method from within your object’s Finalize method.

Finalize methods are called only by the garbage collector and only when the garbage collector is iterating through a list of objects that are ready to be finalized, a list whose sequence is unknown to the application. In other words, the garbage collector can remove unreachable objects in whatever sequence it chooses. Within a Finalize method, references to objects that have already been finalized cause an exception—a fatal error. So, a Finalize method must leave alone any referenced objects, on the assumption that the garbage collector has—or will—take care of cleaning up other managed objects that need to be finalized.

What the Finalize method must do is free any unmanaged resources; for the garbage collector is completely unaware of unmanaged resources, never frees them, and never reclaims unmanaged memory. Failure to explicitly free unmanaged resources will result in memory leaks.

One last word regarding the relationship of Dispose and Finalize, and why this relationship should cause you to add functionality to one of them. A Finalize method is a last-chance cleanup method when a call to a Dispose method is required but has not been made. If the call to Dispose has been made, the call to Finalize is not necessary. When a Dispose method is called, it can tell the garbage collector that the Finalize method does not need to be called. This is done with a static method in the GC class, SuppressFinalize. Incidentally, the ReRegisterForFinalize method allows a class to add back to the finalize list an object that had previously been removed by a call to the SuppressFinalize method.

Additionally, since Finalize is called by the garbage collector, you can be sure that it will be called, at most, once. The same cannot be said for Dispose, which is called by the application and which could be called multiple times. When authoring the Dispose method, you must ensure that subsequent calls will not cause harm to occur or cause exceptions to be raised. The most common way to do this is to provide a static Boolean variable in which to record the fact that the routine has executed. If it has already been executed, return immediately.

### Use the Finalize Method or the Destructor?

The name of the finalizing method for all CLI-compatible languages is Finalize. This standard name is critical to support interoperability between languages. However, the C# compiler defines a different syntax for the finalizing method. The syntax matches the syntax in C++ for class destructors, which is defined with a tilde (~) followed by the class name. While this appears to have a different name from the finalizing method in other languages, the actual method name in the IL code is Finalize. The C# compiler adds two other elements: a try-finally block and a call to the Finalize method in the base class. Because these are the recommended elements for a finalizing method, the C# destructor syntax provides the cleanest and easiest way to implement a finalizing method in C#. This syntax does pose a potential problem. A C++ programmer who is used to C++ destructor syntax in native code might think the C# destructor syntax behaves in a similar fashion. It clearly does not, so C# programmers must be careful to avoid the faux amis in the C# destructor syntax.

a. French for “false friends.”

The presence of two cleanup methods adds a complication: A class might have redundant code. The suggested design pattern for manual object cleanup centralizes the cleanup work in a third method called by the other two methods. This third method, which by convention is called Dispose, differs from the first Dispose method in the number of parameters. The original Dispose method has no parameters. The common Dispose method takes one parameter: a bool flag that indicates which of the first two methods is calling. A value of true indicates that a Dispose method is calling to dispose of an individual object; a value of false indicates that a Finalize method is calling, which means the process is terminating and the garbage collector is calling the Finalize method for all objects.

This difference is sometimes important. When our common Dispose method is called with a value of true, it means a polite caller is advising us that we can clean up. At that point, we want to be sure to clean up any objects that can free up system resources so that our program can continue to run efficiently and well. In particular, we need to call Dispose on any objects that are contained in our object (assuming those objects require a call to Dispose).

When the common Dispose method is called with a value of false, it means the process is shutting down and the garbage collector is running down the list of objects that it knows about that need to have their Finalize methods called. The objects that are left around are the ones that are lost or forgotten, and as such the garbage collector tries to be as efficient as possible to allow the process to terminate quickly. What must be avoided is making a call to Dispose for any contained objects when the garbage collector is calling the Finalize methods. There are two reasons: (1) because the garbage collector is already going to call all such objects, and (2) if we reference an object that has already been cleaned up, we risk causing an exception in our program.

Figure 1.2 shows Disposer, a sample program we wrote to demonstrate the operation of the Dispose and Finalize methods. The five buttons are labeled with five actions that affect the memory use and cleanup of an object.

- 1. Create Object calls the object constructor.
- 2. Dispose calls the object's Dispose method.
- 3. Suppress Finalize calls the GC.SuppressFinalize method on the object.
- 4. DeReference sets the object reference to null.
- 5. Garbage Collect calls the GC.Collect method.

Listing 1.1 shows the event handlers for the five buttons in the Disposer sample program. The ResourceWrapper class has four methods: a constructor, two Dispose methods, and a Finalize method. Each method displays a message box when called, to show the result of the action behind each
