an @ character, it defines a constant character string object of type NSConstantString.

**data encapsulation** The notion that the data for an object is stored in its instance variables and is accessed only by the object's methods. This maintains the integrity of the data.

**delegate** An object directed to carry out an action by another object.

**designated initializer** The method that all other initialization methods in the class, or in subclasses (through messages to super), will invoke.

**dictionary** A collection of key/value pairs implemented under Foundation with the NSDictionary and NSMutableDictionary classes

**directive** In Objective-C, a special construct that begins with an at sign (@). @interface, @implementation, @end, and @class are examples of directives.

**Distributed Objects** The capability of Foundation objects in one application to communicate with Foundation objects in another application, possibly running on another machine.

**dynamic binding** Determining the method to invoke with an object at runtime instead of at compile time.

**dynamic typing** Determining the class to which an object belongs at runtime instead of at compile time. See also static typing.

**encapsulation** See data encapsulation.

**extern variable** See global variable.

**factory method** See class method.

**factory object** See class object.

**formal protocol** A set of related methods grouped together under a name

declared with the @protocol directive. Different classes (not necessarily related) can adopt a formal protocol by implementing (or inheriting) all its required methods. See also informal protocol.

**forwarding** The process of sending a message and its associated argument(s) to another method for execution.

**Foundation framework** A collection of classes, functions, and protocols that form the foundation for application development, providing basic facilities such as memory management, file and URL access, the tasks of archiving and working with collections, strings, and number and date objects.

**framework** A collection of classes, functions, protocols, documentation, and header files and other resources that are all related. For example, the Cocoa framework is used in developing interactive graphical applications under Mac OS X.

**function** A block of statements identified by a name that can accept one or more arguments passed to it by value and can optionally return a value. Functions can be either local (static) to the file in which they're defined or global, in which case they can be called from functions or methods defined in other files.

**garbage collection** A memory-management system that automatically releases the memory used by unreference objects. Garbage collection is not supported in the iPhone runtime environment.

**gcc** The name of the compiler developed by the Free Software Foundation (FSF). gcc supports many programming languages, including C, Objective-C, and C++; gcc is the standard compiler used in Mac OS X for compiling Objective-C programs.