```
System.out.print("1, ");
try {
    throw new OutOfGas();
} catch (OutOfGas e) {
    System.out.print("2, ");
}
System.out.println("3");
```

The catch part has what looks like a parameter, (OutOfGas e). The type OutOfGas defines the exceptions the catch block can catch. But what about that variable e? It actually does work a bit like a parameter. Within the catch block it is a reference to the exception object that was caught.

The exception object can be used to communicate information from the point of the throw to the catcher. For example, all throwable objects contain information about the contents of the stack of activation records at the point of the throw: a stack trace. A stack trace can be used to print an error message showing which method threw the exception, which method called it, and so on back through the stack. Classes derived from Throwable inherit a method printStackTrace( ) that can be used to print out this information.

Another thing all throwable objects have is a string field for storing a detailed error message. This field can be accessed using the getMessage( ) method (again, inherited from Throwable). There is no way to set this message except from the constructor, so a constructor for the OutOfGas class must be defined:

```
public class OutOfGas extends Exception {
    public OutOfGas(String details) {
        super(details);
    }
}
```

This uses a bit of Java not seen before: the keyword super. This particular use of super is a call of the constructor for the superclass (Exception) that takes a String parameter. This initializes all the inherited parts of the OutOfGas object, just like for new Exception(details). In particular, it uses the string details as the value that will be returned by the getMessage( ) method.

A number of things about Java constructors have been ignored so far. All constructors (except in the root class Object) begin with a call to another constructor, either another constructor of the same class or one of the constructors of the base class. If a constructor does not start with such a call, Java supplies a call to the zero-parameter constructor for the base class, super( ), automatically. This insures that all inherited fields are initialized by the constructors for the superclasses that defined those fields. Another thing about constructors that has been ignored