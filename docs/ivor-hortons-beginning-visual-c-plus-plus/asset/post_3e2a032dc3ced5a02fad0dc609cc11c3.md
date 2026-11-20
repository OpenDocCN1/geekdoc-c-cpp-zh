
## WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| --- | --- |
| Destructors | Objects are destroyed using functions called **destructors**. It is essential to define a destructor in native C++ classes to destroy objects which contain members that are allocated on the heap, because the default constructor will not do this. |
| The default copy constructor | The compiler will supply a default copy constructor for a native C++ class if you do not define one. The default copy constructor will not deal correctly with objects of classes that have data members allocated on the free store. |
| Defining a copy constructor | When you define your own copy constructor in a native C++ class, you must use a reference parameter. |
| The copy constructor in value classes | You must not define a copy constructor in value classes; copies of value class objects are always created by copying fields. |
| The copy constructor in reference classes | No default copy constructor is supplied for a reference class, although you can define your own when this is necessary. |
| The assignment operator in native C++ classes | If you do not define an assignment operator for your native C++ class, the compiler will supply a default version. As with the copy constructor, the default assignment operator will not work correctly with classes that have data members allocated on the free store. |
| The assignment operator in value classes | You must not define the assignment operator in a value class. Assignment of value class objects is always done by copying fields. |
| The assignment operator in reference classes | A default assignment operator is not provided for reference classes, but you can define your own assignment operator function when necessary. |
| Native C++ classes that allocate memory on the heap. | It is essential that you provide a destructor, a copy constructor, and an assignment operator for native C++ classes that have members allocated by `new`. |
| Unions | A union is a mechanism that allows two or more variables to occupy the same location in memory. |
| Fields in C++/CLI classes | C++/CLI classes can contain **literal fields** that define constants within a class. They can also contain **initonly fields** that cannot be modified once they have been initialized. |
| Operator overloading | Most basic operators can be overloaded to provide actions specific to objects of a class. You should only implement operator functions for your classes that are consistent with the normal interpretation of the basic operators. |
| The `string` class | The `string` class in the standard library for native C++ provides a powerful and superior way to process strings in your programs. |
| Class templates | A class template is a pattern that you can use to create classes with the same structure, but which support different data types. |
| Class template parameters | You can define a class template that has multiple parameters, including parameters that can assume constant values rather than types. |
| Organizing your code | You should put definitions for your programs in .h files, and executable code — function definitions — in .cpp files. You can then incorporate .h files into your .cpp files by using #include directives. |

## Class Inheritance and Virtual Functions

## WHAT YOU WILL LEARN IN THIS CHAPTER:

- How inheritance fits into object-oriented programming
- Defining a new class in terms of an existing one
- How to use the protected keyword to define a new access specification for class members
- How a class can be a friend to another class
- How to use virtual functions
- Pure virtual functions
- Abstract classes
- When to use virtual destructors

In this chapter, you're going to look into a topic that lies at the heart of object-oriented programming (OOP): class inheritance. Simply put, inheritance is the means by which you can define a new class in terms of one you already have. This is fundamental to programming in C++, so it's important that you understand how inheritance works.

### OBJECT-ORIENTED PROGRAMMING BASICS

As you have seen, a class is a data type that you define to suit your own application requirements. Classes in OOP also define the objects to which your program relates. You program the solution to a problem in terms of the objects that are specific to the problem, using operations that work directly with those objects. You can define a class to represent something abstract, such as a complex number, which is a mathematical concept, or a truck, which is decidedly physical (especially if you run into one on the highway). So, as well as being a data type, a class can also be a definition of a set of real-world objects of a particular kind, at least to the degree necessary to solve a given problem.

You can think of a class as defining the characteristics of a particular group of things that are specified by a common set of parameters and share a common set of operations that may be performed on them. The operations that you can apply to objects of a given class type are defined by the class interface, which corresponds to the functions contained in the public section of the class definition. The CBox class that you used in the previous chapter is a good example — it defined a box in terms of its dimensions plus a set of public functions that you could apply to CBox objects to solve a problem.

Of course, there are many different kinds of boxes in the real world: there are cartons, coffins, candy boxes, and cereal boxes, to name but a few, and you will certainly be able to come up with many others. You can differentiate boxes by the kinds of things they hold, the materials from which they are made, and in a multitude of other ways, but even though there are many different kinds of boxes, they share some common characteristics — the essence of boxiness, perhaps. Therefore, you can still visualize all kinds of boxes as actually being related to one another, even though they have many differentiating features. You could define a particular kind of box as having the generic characteristics of all boxes — perhaps just a length, a width, and a height. You could then add some additional characteristics to the basic box type to differentiate a particular kind of box from the rest. You may also find that there are new things you can do with your specific kind of box that you can't do with other boxes.

It's also possible that some objects may be the result of combining a particular kind of box with some other type of object: a box of candy or a crate of beer, for example. To accommodate this, you could define one kind of box as a generic box with basic “boxiness” characteristics and then specify another sort of box as a further specialization of that. Figure 9-1 illustrates an example of the kinds of relationships you might define between different sorts of boxes.

![](img/285328c3dc38864544b261ce1963585c_591_0.png)

### FIGURE 9-1

The boxes become more specialized as you move down the diagram, and the arrows run from a given box type to the one on which it is based. Figure 9-1 defines three different kinds of boxes based on the generic type, CBox. It also defines beer crates as a further refinement of crates designed to hold bottles. Thus, a good way to approximate the real world relatively well using classes in C++ is through the ability to define classes that are interrelated. A candy box can be considered as a box with all the characteristics of a basic box, plus a few characteristics of its own. This precisely illustrates the relationship between classes in C++ when one class is defined based on another. A more specialized class has all the characteristics of the class on which it is based, plus a few characteristics of its own that identify what makes it special. Let's look at how this works in practice.

### INHERITANCE IN CLASSES

When you define one class based on an existing class, the new class is referred to as a **derived class**. A derived class automatically contains all the data members of the class that you used to define it and, with some restrictions, the function members as well. The class is said to **inherit** the data members and function members of the class on which it is based. The only members of a base class that are not inherited by a derived class are the destructor, the constructors, and any member functions overloading the assignment operator. All other function members, together with all the data members of a base class, are inherited by a derived class. Of course, the reason for certain base members not being inherited is that a derived class always has its own constructors and destructor. If the base class has an assignment operator, the derived class provides its own version. When I say these functions are not inherited, I mean that they don't exist as members of a derived class object. However, they still exist for the base class part of an object, as you will see.

### What Is a Base Class?

A base class is any class that you use as a basis for defining another class. For example, if you define a class B directly in terms of a class A, A is said to be a **direct base class** of B. In Figure 9-1, the CCrate class is a direct base class of CBeerCrate. When a class such as CBeerCrate is defined in terms of another class, CCrate, CBeerCrate is said to be derived from CCrate. Because CCrate is itself defined in terms of the class CBox, CBox is said to be an **indirect base class** of CBeerCrate. You'll see how this is expressed in the class definition in a moment. Figure 9-2 illustrates the way in which base class members are inherited in a derived class.

| Base Class | Inherited Members | Derived Class |
| :--- | :--- | :--- |
| Data Members | | Data Members |
| Function Members | | Function Members |
| Constructors | No | |
| Destructor | No | |
| Overloaded = operator | No | |
| Other Overloaded Operators | | Other Overloaded Operators |
| | | Own Data Members |
| | | Own Function Members |
| | | Own Constructors |
| | | Own Destructors |
