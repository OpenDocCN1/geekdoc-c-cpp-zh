
Note: Sometimes, you will want to have a read-write property, but only make it readable in the public interface. Class extensions provide a mechanism for doing this. If you declare the property read-only in the main interface, but then redeclare it read-write in the class extension, an @synthesize directive in the main @implementation will create the setter and getter. However, attempts to use the setter anywhere that the class extension is not visible will create a compiler error.

option, for a reason that is hopefully obvious: Things that are not objects do not respond to -retain or -copy messages.

One exception to this is C pointer types that are declared with __attribute__((NSObject)). This attribute tells the compiler that the C type is really an Objective-C object. Core Foundation objects and blocks (see the “Using Closures” section) are common examples of this. They are exposed in headers that may be included in C programs, so they do not explicitly expose Objective-C types, but they may be used as Objective-C objects in Objective-C.

Which of the other two options to use generally depends on the property type. If it doesn’t implement the NSCopying protocol retain is your only option. If it does, you should decide whether aliasing of the property will break your code. If it will, use copy; otherwise, use retain. For immutable objects, which return self in response to a -copyWithZone: message, these will be equivalent.

Once you have declared a property interface, you must provide an implementation. Properties are just a way of defining accessor methods. The property a in the last example is implemented with -a and -setA: methods. The first returns the value of the property, and the second sets it to a new value.

> Note: The dot syntax is one of the most controversial changes that Apple has made to Objective-C. It violates one of the core principles of Objective-C—that new semantics should always use new syntax—by reusing the structure field accessor syntax for message sending. The dot syntax is also very useful for hiding bad design; it encourages very indirect references, which violate the Law of Demeter.

You can implement these methods yourself. You might also inherit them from a superclass. If this is the case, the compiler might not be able to see them and will generate a warning. You can suppress this by providing an @dynamic line for the property. This tells the compiler that the methods do really exist and will be resolved at run time.

Alternatively, you can use @synthesize to tell the compiler to generate the accessor methods for you. Synthesized property methods refer to the instance variable with the same name as the property. These methods call a runtime library function with the offset of the instance variable and some flags indicating the kind of property.

With older Objective-C ABIs, instance variables all needed to be declared in the @interface description so that the compiler could turn them into C structures. With a non-fragile ABI, this is not the case. The @synthesize directive can create new instance variables that are not part of the class's public interface.

## Understanding self, _cmd, super

```
id method(id self, SEL _cmd, ...);
```

From: object.m

Every Objective-C method is compiled to a function. This has two hidden arguments: self and _cmd. The first of these is quite obvious: It's the receiver of the message. If it's an instance message self will be an instance of the class. If it's a class message, it will be the class itself.

In C++, the this keyword is almost equivalent to self in Objective-C, but with one crucial difference: self is not a keyword. It is the name of an argument. Assigning to this in C++ will cause an error. Assigning to self in Objective-C is permitted.

The second hidden argument is the *selector* for the message. This is required for things such as forwarding to work correctly. When you send a message to an object that the object doesn't know how to handle, it will construct an NSInvocation object encapsulating the message and then pass it to `-forwardInvocation:`.

Because neither of these hidden arguments are keywords, you may use them both outside of methods as identifiers, although the C specification reserves identifiers that start with an underscore for the implementation, so it is probably best not to use `_cmd`. The normal scoping rules apply, so you can also declare a variable called `self` inside of a method and have it hide the version that was passed as a parameter. The compiler will generate a warning if you do this, because it's a stupid thing to do, but it is semantically valid.

The **super** pseudo-variable is a bit more complicated. This is only valid when used as the receiver of a message. It will generate a message send where `self` is the receiver but where the method is looked up in the superclass, not the current class. This is how you call methods that you have overridden.

Sending messages to **super** uses a different method lookup function that takes a pointer to an `objc_super` structure as the argument. This structure contains both the target class and the target object.

The superclass is fixed at compile time. When you compile an Objective-C class, all messages to **super** will be looked up on the class that is defined as the superclass in the class interface.

For most code, this doesn't matter, but it's something that you need to remember if you are using the runtime library functions to add methods to a class. If the method you are attaching to a new class sends messages to **super**, it will send them to the wrong class.

It's also worth noting that message sends to the superclass are implemented differently in categories with the GNU runtime. The class implementation context is in the same compilation unit as the class structure, because the class structure is generated by the compiler from the code contained in the **@implementation** context. The superclass pointer can be found just by looking this up and getting the superclass field.

In a category, the class structure is not available. It must be looked up at run time. This makes superclass messages slower when sent from methods defined in categories. The Apple runtimes work around this by making the linker resolve the external class reference.

The reason for the dynamic lookup is to support class posing, a technique where one class replaces the definition of another at run time. With the Modern Apple runtime, class posing is no longer supported. Every class exports its structure as a public symbol, so the linker will resolve the class pointers at load time.

The interaction between class posing and categories is subtly different between the legacy Apple runtime and the GNU runtimes, but you can avoid worrying about this by simply avoiding using class posing. This is a good idea anyway. There are lots of corner cases where posing doesn't behave quite as you might expect, and it's very easy to use it to write code that works fine for you but doesn't work on an almost identical machine.

## Understanding the isa Pointer

```
typedef struct objc_object *id;
struct objc_object
{
    id isa;
};
```

From: object.m

In C++, classes are structures. You can subclass a C structure as a C++ class. When you call a method on a C++ class, you are really calling a C function with a mangled name and a pointer to the structure as the first (hidden) argument.

In Objective-C, structures and classes are very different. Before the introduction of non-fragile ABIs, you could use the `@defs` keyword in a structure definition to create a structure with the same layout as a class, but you could not use classes and structures interchangeably.

The difference between an object and a structure is that you can send a message to a class. This works because the first instance variable in a structure is a pointer to the class structure. This instance variable is, by convention, called isa, as in “this object is a ...” If you define a new root class, you must remember to add this instance variable.

As with the self and _cmd hidden arguments, the isa pointer is just another instance variable; it is not a keyword. Contrast this with calling a virtual method in C++. A C++ object that has virtual methods contains a (hidden) pointer to a vtable. This is a simple array of function pointers. When you call a method, the compiler dereferences the vtable pointer and calls the function at the correct offset.

You cannot use the vtable to find anything out about the object, and its layout is part of the target platform’s ABI definition, not part of the language. The isa pointer is very different. It is an explicit instance variable, and therefore it’s accessible just like any other instance variable. It points to a Class, which is a typedef provided by the Objective-C runtime headers² and defined as either an opaque type or a pointer to a public C structure, depending on the runtime.

² Clang treats it as a built-in type if a definition is not provided.
