```
id currentObject;
...
if ([currentObject conformsToProtocol: @protocol (Drawing)] == YES)
{
 // Send currentObject paint, erase and/or outline msgs
 ...
}
```

The special @protocol directive as used here takes a protocol name and produces a Protocol object, which is what the conformsToProtocol: method expects as its argument. To test to see if currentObject has implemented the optional outline method, you could write this:

```
if ([currentObject respondsToSelector: @selector (outline)] == YES)
 [currentObject outline];
```

You can enlist the aid of the compiler to check for conformance with your variables by including the protocol name inside angular brackets after the type name, like this:

```
id <Drawing> currentObject;
```

This tells the compiler that currentObject will reference objects that conform to the Drawing protocol. If you assign a statically-typed object to currentObject that does not conform to the Drawing protocol (say that you have a Square class that does not conform), the compiler issues a warning message that looks like this:

warning: class 'Square' does not implement the 'Drawing' protocol

This is a compiler check here, so assigning an id variable to currentObject would not generate this message because the compiler has no way of knowing whether the object stored inside an id variable conforms to the Drawing protocol. You can list more than one protocol if the variable will hold an object conforming to more than one protocol, as in this line:

```
id <NSCopying, NSCoding> myDocument;
```

When you define a protocol, you can extend the definition of an existing one. This protocol declaration says that the Drawing3D protocol also adopts the Drawing protocol:

```
@protocol Drawing3D <Drawing>
```

Thus, whichever class adopts the Drawing3D protocol must implement the methods listed for that protocol, as well as the methods from the Drawing protocol.

Finally, a category also can adopt a protocol, like this:

```
@interface Fraction (Stuff) <NSCopying, NSCoding>
```

Here Fraction has a category, Stuff (okay, not the best choice of names!), that adopts the NSCopying and NSCoding protocols.

As with class names, protocol names must be unique.