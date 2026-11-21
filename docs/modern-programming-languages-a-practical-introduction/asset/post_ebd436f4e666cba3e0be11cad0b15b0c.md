
- In statically type checked languages, a class can serve as a type. Objects (or references to objects) can have a class or superclass as their static type.
- In some languages, including Java, a class can include static fields and methods. Static fields have only one instance, not one per object. Static methods are called without an object of the class to operate on, so they can access static fields only.
- A class can serve as a labeled namespace (as was shown in Chapter 10). In some languages, a class can control the degree to which its contents are visible outside the class.

## Prototypes

Imagine an object-oriented language without classes. How would it work? With classes, the constructor for a class can create a new object, like this:

```
x = new Stack();
```

Without classes, an object could be created from scratch by listing all its methods and fields on the spot:

```
x = {
  private Node top = null;
  public boolean hasMore() {
    return (top != null);
  }
  public String remove() {
    Node n = top;
    top = n.getLink();
    return n.getData();
  }
  ...
}
```

Alternatively, if an object y is similar to the one that needs to be created (a stack of some kind), y could be used as a prototype for the new object. y could be copied and then have some of its fields modified:

```
x = y.clone();
x.top = null;
```

Object-oriented languages that work this way are called prototype-based languages. Self is an example of such a language. A prototype is just an object that is copied to make other, similar objects. Prototype-based languages have constructs for creating objects from scratch (by defining methods and fields) and for making modified copies of existing objects. When making modified copies, a program not only can change the contents of fields, but also can add or remove fields or methods.

This is only one part of getting along without classes; that is, creating new objects without the class-and-constructor mechanism. But if you look back at the list of things classes do in class-based languages, you will see several other things a classless language must do without. Without classes, it is difficult to devise useful static types for objects. Most prototype-based languages are not statically type checked at all, so they do not need static types for objects. Without classes, there is no framework on which to build a static inheritance hierarchy. Many prototype-based languages use a related dynamic mechanism called delegation, which is discussed below.

There is also a philosophical difference between class-based and prototype-based languages. For example, consider the question, “What is a cat?” The class-based language answers with a list of properties (that is, fields and methods): “A cat is an animal with four legs, a tail, fur, and whiskers that can run, jump, eat, catch mice...” By contrast, the prototype-based language answers with an example: “A cat is like Tabby here.” The meaning of “like Tabby” is flexible. The more things something has in common with the prototypical Tabby, the more catlike it is. Even if it cannot catch mice it can still be a cat, according to this definition, since it can still have a lot in common with Tabby. People who like the prototype approach argue that the class approach is too crisp to accurately model the natural fuzziness of many concepts.

## Inheritance

The general idea of inheritance is simple enough. Two classes, a base class and a derived class, have a relationship such that the derived class gets things from the base class. But exactly what a derived class gets from its base class (or classes) varies considerably from language to language. Here are some of the points on which languages differ:

- Can a derived class have more than one base class? That is, does the language support multiple inheritance? Languages that allow only single inheritance include Smalltalk and Java. Languages that support multiple inheritance include C++, CLOS, and Eiffel. Some of the complexities of multiple inheritance were discussed in Chapter 15.

- Must a derived class inherit all the methods and fields of the base class, or can it pick and choose? Derived classes in Java inherit all methods and fields. In Sather, a derived class can *rename* inherited methods (which can be used to work around some of the complexities of multiple inheritance), or it can simply undefine them.

- Is there a common root to the inheritance hierarchy—a class from which all other classes inherit? Java has one (the class `Object`). C++ does not.

- What happens when a derived class has a method or field definition with the same name and type as an inherited one? In Java, method definitions in the derived class can sometimes override matching inherited method definitions. But not always; a method definition in the base class can be declared final, indicating that no overriding is permitted. And overriding is not permitted to restrict the visibility of methods, for example, by overriding a public definition with a private one. Field definitions in the derived class hide matching definitions in the base class, but the base-class definitions are still present and can be accessed using namespace constructs. Such details differ considerably from language to language.

- Does a derived class inherit specification from the base class? In Java, a derived class inherits a collection of method obligations from the base class. These are method prototypes for which matching method definitions must be supplied. This is a rudimentary kind of specification. Some languages, like Eiffel, take the idea of inherited specification much further. For example, an Eiffel class inherits invariants specified for its base class. Invariants are assertions about the class that are always true; for example, the assertion that an integer field is always positive. A derived class is not allowed to break its inherited invariants.

- Does a derived class inherit membership in types from the base class? In Java, a derived class inherits membership in all the types of the base class—all its interfaces, all its inherited types, and the base-class type itself.

Prototype-based languages cannot have inheritance in the usual sense, since they have no classes. The corresponding mechanism for prototype-based languages is called delegation. When an object gets a method call that it cannot handle, it can arrange to delegate it to another object. If an object delegates to the object from which it was originally cloned, delegation can end up working quite a bit like inheritance. But delegation can be more elaborate. Some languages permit an object to choose an arbitrary object to delegate to and to change its delegation as the program runs.

## Encapsulation

Encapsulation is an important part of virtually all modern programming languages, not just the object-oriented ones. Without encapsulation, every part of a program is visible to every other part. This sounds nice and friendly, but it makes large programs extremely difficult to develop and maintain. Decades of practical experience have taught programmers the importance of building large programs from small parts whose correctness can be judged in isolation. Programming languages help by offering constructs that enforce, or at least encourage, the isolation of small parts. Encapsulated parts present a controlled interface to the rest of the program. Beyond that defined interface, their internal workings are invisible and independent. In object-oriented languages, these encapsulated parts are the objects.

One important tool for encapsulation in Java is the controlled visibility of the fields and methods of an object. If a field is declared to be private, only the methods of the class can access it. The rest of the program does not need to be checked to make sure no one else writes to that field, because the language system enforces the declared visibility. Similarly, if a method is declared to be private, there can be no calls to that method from other parts of the program. It is part of the invisible, independent, encapsulated workings of objects of that class.

Java interface types provide another kind of aid for encapsulation. When you work with a reference variable whose declared type is an interface name, you are permitted to use only the methods that are part of that interface. A compile-time error will alert you if you try to use any of the other methods and fields that may be offered by the object in question. This is not as strict as controlling the visibility of the fields—you could always use a typecast to access the other visible parts of the object. But it does encourage, if not enforce, encapsulation.

Other object-oriented languages vary in the amount of encapsulation they provide. Some, like Smalltalk, Loops, and Self, provide little; all fields and all methods are, in effect, public. Eiffel, by contrast, provides very precise control over visibility; methods and fields (“features,” in Eiffel parlance) can be made visible to a specified set of client classes. Other languages, like Dylan, allow access to fields only through accessor and mutator functions, which are included at the programmer’s discretion. (That is the style followed in this book’s Java examples, but Java also allows direct access to fields, while Dylan does not).

## Polymorphism

Polymorphism plays a role in many modern languages, but object-oriented languages have a peculiar need for it. When objects of different classes have a method of the same name and type, it often makes sense to be able to call that method in contexts where the exact class of the object is not known at compile time. For example, both stack objects and queue objects may have an add method, and that method might have to be used in contexts where it is not known at compile time whether the container being added to is a stack or a queue. To make this work in a statically type checked language, some kind of polymorphism is necessary.

As was shown for Java in Chapter 15, the declared type of a reference variable and the exact class of an object to which that variable refers at runtime are not necessarily the same. In Java, the declared type may be a base class extended by
