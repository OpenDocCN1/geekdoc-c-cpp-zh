> Note
Note the use of the optional directive here. Any methods that are listed following that directive are optional. That is, an adopter of the Drawing protocol does not have to implement the outline method to conform to the protocol. (And you can subsequently switch back to listing required methods using the @required directive inside the protocol definition.)

So if you create a subclass of GraphicObject called Rectangle and advertise (that is, document) that your Rectangle class conforms to the Drawing protocol, users of the class will know that they can send paint, erase, and (possibly) outline messages to instances from that class.

> Note
Well that's the theory, anyway. The compiler lets you say that you conform to a protocol and issues warning messages only if you don't implement the methods.

Notice that the protocol doesn't reference any classes it's classless. Any class can conform to the Drawing protocol, not just subclasses of GraphicObject.

You can check to see whether an object conforms to a protocol by using the conformsToProtocol: method. For example, if you had an object called currentObject and wanted to see whether it conformed to the Drawing protocol so you could send it drawing messages, you could write this:

```
id currentObject;
...
if ([currentObject conformsToProtocol: @protocol (Drawing)] == YES)
{
  // Send currentObject paint, erase and/or outline msgs
  ...
}
```

The special @protocol directive as used here takes a protocol name and produces a Protocol object, which is what the conformsToProtocol: method expects as its argument.

You can enlist the aid of the compiler to check for conformance with your variables by including the protocol name inside angular brackets after the type name, like this:

```
id <Drawing> currentObject;
```

This tells the compiler that currentObject will contain objects that conform to the drawing protocol. If you assign a statically typed object to currentObject that does not conform to the drawing protocol (say that you have a Square class that does not conform), the compiler issues a warning message that looks like this:

warning: class 'Square' does not implement the 'drawing' protocol