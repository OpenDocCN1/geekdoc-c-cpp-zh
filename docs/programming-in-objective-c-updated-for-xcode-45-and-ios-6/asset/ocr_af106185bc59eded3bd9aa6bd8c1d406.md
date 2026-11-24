**property declaration** A way to specify attributes for instance variables that enables the compiler to generate leak-free and thread-safe accessor methods for instance variables. Property declarations can also be used to declare attributes for accessor methods that will be dynamically loaded at runtime.

**property list** A representation of different types of objects in a standardized format. Property lists are typically stored in XML format.

**protocol** A list of methods that a class must implement to conform to or adopt the protocol. Protocols provide a way to standardize an interface across classes. See also formal protocol and informal protocol.

**receiver** The object to which a message is sent. The receiver can be referred to as self from inside the method that is invoked.

**reference count** See retain count.

**retain count** A count of the number of times an object is referenced. It's incremented by sending a retain message to the object, and it's decremented by sending a release message to it.

**root object** The topmost object in the inheritance hierarchy that has no parent.

**runtime** The time when a program is executing; also the mechanism responsible for executing a program's instructions.

**selector** The name used to select the method to execute for an object. Compiled selectors are of type SEL and can be generated using the @selector directive.

**self** A variable used inside a method to refer to the receiver of the message.

**set** An unordered collection of unique objects implemented under Foundation with the NSSet, NSMutableSet, and NSCountedSet classes.

**setter method** An accessor method that sets the value of an instance variable. See also getter method.

**statement** One or more expressions terminated by a semicolon.

**statement block** One or more statements enclosed in a set of curly braces. Local variables can be declared within a statement block, and their scope is limited to that block.

**static function** A function declared with the static keyword that can be called only by other functions or methods defined in the same source file.

**static typing** Explicitly identifying the class to which an object belongs at compile time. See also dynamic typing.

**static variable** A variable whose scope is limited to the block or module in which it is defined. Static variables have default initial values of 0 and retain their values through method or function invocations.

**structure** An aggregate data type that can contain members of varying types. Structures can be assigned to other structures, passed as arguments to functions and methods, and returned by them as well.

**subclass** Also known as a child class, a subclass inherits the methods and instance variables from its parent or superclass.