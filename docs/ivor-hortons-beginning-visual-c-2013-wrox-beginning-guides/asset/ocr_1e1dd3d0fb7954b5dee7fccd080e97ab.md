# The Indirect Member Selection Operator

The indirect member selection operator, ->, is specifically for accessing members of a struct or a class through a pointer; this operator is also referred to as the indirect member access operator. The operator looks like a little arrow (–>) and is formed from a minus sign (–) followed by the symbol for greater than (>). You could use it to rewrite the statement to access the top member of aRect through the pointer pRect, as follows:

```
pRect->top += 10;          // Increment the top member by 10
```

This is much more expressive of what is going on, isn't it? You'll see a lot more of the indirect member selection operator throughout the rest of the book.

# TYPES, OBJECTS, CLASSES, AND INSTANCES

Before I get into the language, syntax, and programming techniques for classes, I'll first explain how your existing knowledge relates to the concept of classes. So far, you've learned that you can create variables that can be any of a range of fundamental data types: int, long, double, and so on. You have also seen how you can use the struct keyword to define a structure type that you can use as the type for a variable representing a composite of several other variables.

The variables of the fundamental types don't allow you to model real-world objects (or even imaginary objects) adequately. It's hard to model a box in terms of an int, for example; however, you can use the members of a struct to define a set of attributes for such an object. You could define variables length, width, and height to represent the dimensions of the box and bind them together as members of a Box structure, as follows:

```
struct Box
{
    double length;
    double width;
    double height;
};
```

With this definition of a new data type called Box, you can define variables of this type just as you did with variables of the basic types. You can then create, manipulate, and destroy as many Box objects as you need to in your program. This means that you can model objects using structs and write your programs around them.

So — that's object-oriented programming all wrapped up, then? Well, not quite. Object-oriented programming (OOP) is based on three basic concepts relating to object types (encapsulation, polymorphism, and inheritance), and what you have seen so far doesn't quite fit the bill. Don't worry about what these terms mean for the moment — you'll explore that in the rest of this chapter and throughout the book.

The notion of a struct in C++ goes far beyond the original concept of a struct in C — it incorporates the object-oriented notion of a class. This idea of classes, from which you can create your own data types and use them just like the native types, is fundamental to C++, and the class keyword was introduced into the language to describe this concept. The keywords struct and class are almost identical in effect. They differ in the access control to the members, which you'll learn more