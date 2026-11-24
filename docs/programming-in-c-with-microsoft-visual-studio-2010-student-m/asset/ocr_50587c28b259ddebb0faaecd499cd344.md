To put it simply, a delegate is a reference to a method. A delegate defines the signature of the method; for example, a delegate may specify that a method takes two string parameters and returns an integer. At run time, you can associate a delegate with any method that matches this signature. To call the method, you invoke the delegate.

# Multicast Operations

Another common use for decoupling an operation from a method is multicast operations. If an operation is multicast, several methods can implement the same operation. You can add references to all of the implementing methods to the delegate, and when the delegate is invoked, the runtime will invoke each method in turn. When you use a multicast operation, the implementing methods are called in sequence according to when they were added to the delegate. However, note that if one of the methods throws an unhandled exception, there is no guarantee that the application will call subsequent methods.

Question: If you develop a class library and want to enable developers who write consuming applications to run code after an asynchronous method call completes, how can you provide this functionality?