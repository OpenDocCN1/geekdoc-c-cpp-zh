> However, class names are in the same name space as global variables and defined types. A program can't have a defined type with the same name as a class.

# Using id and nil

As part of its extensions to C, Objective-C adds two built-in types that you will use.

id is a generic type that's used to refer to any kind of object regardless of class — id is defined as a pointer to an object data structure. All objects, regardless of their instance variables or methods, are of type id. You use id when I explain protocols in Chapter 16. For now, just keep this in mind.

Similarly, the keyword nil is defined as a null object, an id with a value of 0. You use it starting in Chapter 7.

id, nil, and the other basic types of Objective-C are defined in the header file objc/objc.h.

![](bbox=[0.05, 0.43, 0.16, 0.51])