Finalize method is calling, which means the process is terminating and the garbage collector is calling the Finalize method for all objects.

This difference is sometimes important. When our common Dispose method is called with a value of true, it means a polite caller is advising us that we can clean up. At that point, we want to be sure to clean up any objects that can free up system resources so that our program can continue to run efficiently and well. In particular, we need to call Dispose on any objects that are contained in our object (assuming those objects require a call to Dispose).

When the common Dispose method is called with a value of false, it means the process is shutting down and the garbage collector is running down the list of objects that it knows about that need to have their Finalize methods called. The objects that are left around are the ones that are lost or forgotten, and as such the garbage collector tries to be as efficient as possible to allow the process to terminate quickly. What must be avoided is making a call to Dispose for any contained objects when the garbage collector is calling the Finalize methods. There are two reasons: (1) because the garbage collector is already going to call all such objects, and (2) if we reference an object that has already been cleaned up, we risk causing an exception in our program.

Figure 1.2 shows Disposer, a sample program we wrote to demonstrate the operation of the Dispose and Finalize methods. The five buttons are labeled with five actions that affect the memory use and cleanup of an object.

+   1. Create Object calls the object constructor.
+   2. Dispose calls the object's Dispose method.
+   3. Suppress Finalize calls the GC.SuppressFinalize method on the object.
+   4. DeReference sets the object reference to null.
+   5. Garbage Collect calls the GC.Collect method.

Listing 1.1 shows the event handlers for the five buttons in the Disposer sample program. The ResourceWrapper class has four methods: a constructor, two Dispose methods, and a Finalize method. Each method displays a message box when called, to show the result of the action behind each