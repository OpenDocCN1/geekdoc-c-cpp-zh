the compiler to generate the accessor methods for you. Synthesized property methods refer to the instance variable with the same name as the property. These methods call a runtime library function with the offset of the instance variable and some flags indicating the kind of property.

With older Objective-C ABIs, instance variables all needed to be declared in the @interface description so that the compiler could turn them into C structures. With a non-fragile ABI, this is not the case. The @synthesized directive can create new instance variables that are not part of the class's public interface.

# Understanding self, _cmd, super

```
id method(id self, SEL _cmd, ...);
```

From: object.m

Every Objective-C method is compiled to a function. This has two hidden arguments: self and _cmd. The first of these is quite obvious: It's the receiver of the message. If it's an instance message self will be an instance of the class. If it's a class message, it will be the class itself.

In C++, the this keyword is almost equivalent to self in Objective-C, but with one crucial difference: self is not a keyword. It is the name of an argument. Assigning to this in C++ will cause an error. Assigning to self in Objective-C is permitted.