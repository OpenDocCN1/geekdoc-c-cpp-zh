# Why Decouple an Operation from a Method?

![](bbox=[0.2, 0.15, 0.87, 0.5])

# Key Points

When you develop applications by using Visual C#, in most cases, you invoke methods explicitly, by name. The logical operation and the physical implementation of that operation in the form of a method are tightly coupled. However, there are times when this approach is not suitable. For example, you may develop a framework that can invoke different methods to perform an operation depending on criteria determined dynamically when the application runs. One way to implement this functionality is to use a series of if or switch statements, but this is a static approach and depends on the various methods being available when the code is written. A more extensible approach is to use delegates.

Another scenario concerns callback methods. Third-party vendors who provide assemblies with methods that you can invoke asynchronously frequently enable you to specify a method in your code to run when their method has completed. These third-party vendors are unlikely to know in advance the names of all of your methods, so instead they can provide a delegate that you can associate with one or more of your methods.